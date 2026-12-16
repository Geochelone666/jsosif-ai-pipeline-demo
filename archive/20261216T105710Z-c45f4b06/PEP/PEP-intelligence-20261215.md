# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T10:57:31.136439+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 15 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 138.8100 |
| Return 1D (%) | 3.6127 |
| Return 1W (%) | 0.8427 |
| Return 1M (%) | -3.5352 |
| Return YTD (%) | 0.7310 |
| Return 1Y (%) | -4.0364 |
| Annualized volatility (%) | 22.1690 |
| Beta vs SPY | -0.1554 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.0944 |
| Downside deviation (rf=0, %) | 14.9763 |
| Sortino (rf=0) | -0.1398 |
| Historical VaR 95% (1D, %) | 2.2257 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1082 |
| Tracking error vs SPY (%) | 28.3497 |
| P/E (trailing) | 17.45 |
| P/B | 8.40 |
| EV/EBITDA | 11.90 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.00 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.83 |
| MA50 | 135.6581 |
| Close vs MA50 (%) | 2.3234 |
| MA200 | 140.1804 |
| Close vs MA200 (%) | -0.9776 |
| RSI (14, Wilder) | 52.3596 |
| MACD (12,26) | -0.3072 |
| MACD signal (9) | 0.3910 |
| MACD histogram | -0.6982 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 138.8100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.6127 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8427 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.5352 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.7310 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.0364 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1690 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9763 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1398 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2257 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1082 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.3497 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1554 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0944 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.9979 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8317 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4536 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.3596 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6982 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.3234 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.9776 -> Slightly below the moving-average trend level.

## TAILWINDS

### PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Summary: PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5>

### Pepsi names new heads of U.S. food and beverage units, shelves supply chain integration -- Bloomberg
- Summary: PepsiCo appoints new leaders for its U.S. food and beverage units and announces supply chain integration initiatives, signaling strategic focus on operational efficiency.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPeU9lazhCMVZ2Q2NSNDdVemd2cmdxYnVvT1pVRl9DWTk2Z1U5T2d0d0FkdVZLOE45VzFIR0VJTE40cTBmUldadHkzaU9CX0NCNWtJMlUyT0hXS3hBUFJlLW1lVnhaSEZfb2RvZWMzSy1uWUxKNmdYRW82cUdzeWNJTENBUC14MFNEQU9XdkpwaFhUUTZZa0I5SG5ScktXQ2dYNU1DUTM5Sk1wSXZJVG9SQmFLb3B3MzI1Q3R4MExEVQ?oc=5>

### PepsiCo Stock Looks Undervalued: Is It a Smart Buy or Risky Bet?
- Summary: Analysts discuss whether PepsiCo’s current valuation represents a buying opportunity or a potential risk, highlighting market sentiment and valuation metrics.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNekR3cUI5SEx4emFkUC02ZkxfdGc3VUdvZVBOTHhiaU1fb1Z5aThEQXV4NmtydlYxZTd6OVVvUHF2RUNwdTJyTXh0WVBPNmlJUmRraDN3S0VpNkZIckwtLUJzdnNvZC15M1BQNTZySEJLTWdZcVhJYXoxRkxrc0JNSEZNWFhILVJhblJfcWtYY1QwUnM?oc=5>

### PepsiCo (PEP) Stock Moves -1.71%: What You Should Know
- Summary: The stock fell 1.71%, prompting investors to review recent performance and market factors influencing the decline.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOSWtTYlFCNFppOTBsRkM2Z01yTHFFSGNGcnJlaDJVUUM1bzBSak1SUlB0bGJteWlZU1AzMzhZRVhySVhINTdid1lIS21qTW5RdXlKUU84VVVwUEFXc204Uml6cW94dTl0M3M3cER2UnF5ejQyOFp2czByT21RUnAxWmp1d1paTGRUcm1qWWJFaW9UTVR1?oc=5>

## HEADWINDS

### PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Summary: PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5>

### PepsiCo (PEP) Stock Looks Discounted On Its 11% Three Year Slide
- Summary: PepsiCo (PEP) Stock Looks Discounted On Its 11% Three Year Slide
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNYTBuYlZuRDRpWjlOYURHNVh0OF9rQS1qQjY4WS1RcEFsc1Z6ZlBKeEpWdDFUU0M2RXhfN3N5aUFldXlUaHhyWDlLYjA0dDlZdlpaYjNLWV9MSFJLb1RvZ0pKMlVwNDJmWGpBa3ZIOE1uaWxDbTRfa200bjJUN3VQUHF3YVdaX2Q5ZTVpbGVUZ0R5RnFTRW1BcmlVUWFYc3RwdWtxS1BZekJGdHpDNkRsYVg1b2JvT29pbl9Ba3I2ZVNuZjNVMXFydlNnYXhETTVNMXBZZtIB2gFBVV95cUxQM2N6ZUVKeDBmUWVvUVhIMHhBRWZkRVlJbzI0ckRkSXhndTlEb3N5VWt5MFdfN0pQbXJSWkpYMkVRbnJ4UkRXUkhIVDJ0d3NOSW1MblVXVmJibWFYSndkWU1rQkpmTVdya1NGdnN3X1JabGFrdGI4LWpNQlFRSGlCY1FsMW5IRDIzaTlvQ1E4RkJUVHoxYi1fQWNPLUZkRnpzb1pYcUVSQ3RMREpGVTJnaWJkUWlwNWNJYUg2VmZWS3NHRUlJc2lwV0Q5VkRxbXBzcVZYU0lhNkxQUQ?oc=5>

### PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Summary: PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5>

## CATALYSTS

### PepsiCo Stock Sits Out the 2026 Rally, and the 4.3% Dividend Is Drawing Bargain Hunters
- Summary: PepsiCo Stock Sits Out the 2026 Rally, and the 4.3% Dividend Is Drawing Bargain Hunters
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5peUlTQkd3czE3NUV3SnlKblZFajdJYy1mQ1FPbnNJeldwQWtZUWZ5YS1pUXB4R1dpTXZ2TEFzMUtoRmUzNWU3VEY0M0RTNHNpY3JzcHFUSzVBSlVkWFFTSFFkZmkyWVdKRF9lSDRGU0J3ZmpjX2c?oc=5>

### PepsiCo, Inc. Tokenized Stock (Robinhood): Funding, Investors, Team and Key Events
- Summary: Launch of tokenized PepsiCo shares introduces new product offering.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMibkFVX3lxTE1tMzFyeWNabGt6LTUyWEFxZEVubjdoUzA4SXlHalFoUFdfTUFpa3JuME55ZFI2RHYzTk9qUlB2alJTT0pVcXVySmtvTFgtUmVwVFlOczFKMXdXdzUybEhncTJCRXU3T0NIbWtuVXRn?oc=5>

## RISKS

### Is the master plan at PepsiCo to split into two companies? (PEP:NASDAQ)
- Summary: Speculation that PepsiCo may split into two entities, potentially affecting shareholder value.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5>

### PepsiCo rises as potential leadership change puts turnaround in focus
- Summary: Potential leadership change could drive turnaround, high impact.
- Date: 2026-12-14 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5>

### PepsiCo Stock (PEP) Climbs 3% amid Report That Board May Replace CEO Ramon Laguarta
- Summary: Board may replace CEO Ramon Laguarta, potentially impacting leadership stability.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5>

### PepsiCo gains as investors weigh possible leadership shake-up
- Summary: Investors consider potential leadership change, adding uncertainty to PepsiCo's outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPS2VzeEludEIzb3VTZEZxN1FweE5zaDMtSjJNU0N4SEJ2eVJRRG1MZlk4ajNYMGxWdDdhOHYyYXVCNkJndlZydEhBa0t1S2Y4dXlNbVNwem1DSUhycDl2b1FaSGpJdlgwRms1X0djZ2VQZ3RoQkZnWmhSdlFKWC1yejktaWExTGhvMUFQVF9yR05MN1Q5eGxVY1Rn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.45** | **8.40** | **11.90** | **5.60** | **187,186,118,656.00 USD** | **-4.04** |
| KO | 27.37 | 10.74 | 24.62 | 7.40 | 401,496,539,136.00 USD | 35.81 |
| MNST | 39.45 | 8.63 | 27.31 | 16.70 | 84,956,020,736.00 USD | 16.07 |
| KDP | 29.63 | 1.73 | 15.61 | 70.60 | 46,111,961,088.00 USD | 15.28 |

Peers fetched as_of: 2026-12-15; PEP reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPeU9lazhCMVZ2Q2NSNDdVemd2cmdxYnVvT1pVRl9DWTk2Z1U5T2d0d0FkdVZLOE45VzFIR0VJTE40cTBmUldadHkzaU9CX0NCNWtJMlUyT0hXS3hBUFJlLW1lVnhaSEZfb2RvZWMzSy1uWUxKNmdYRW82cUdzeWNJTENBUC14MFNEQU9XdkpwaFhUUTZZa0I5SG5ScktXQ2dYNU1DUTM5Sk1wSXZJVG9SQmFLb3B3MzI1Q3R4MExEVQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNekR3cUI5SEx4emFkUC02ZkxfdGc3VUdvZVBOTHhiaU1fb1Z5aThEQXV4NmtydlYxZTd6OVVvUHF2RUNwdTJyTXh0WVBPNmlJUmRraDN3S0VpNkZIckwtLUJzdnNvZC15M1BQNTZySEJLTWdZcVhJYXoxRkxrc0JNSEZNWFhILVJhblJfcWtYY1QwUnM?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOSWtTYlFCNFppOTBsRkM2Z01yTHFFSGNGcnJlaDJVUUM1bzBSak1SUlB0bGJteWlZU1AzMzhZRVhySVhINTdid1lIS21qTW5RdXlKUU84VVVwUEFXc204Uml6cW94dTl0M3M3cER2UnF5ejQyOFp2czByT21RUnAxWmp1d1paTGRUcm1qWWJFaW9UTVR1?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOeXNoVTVNdzRtWDhpa05lajJVSGlRTlhiMjVkRDhNdDZfblVVWW5YdVNKYnduRnFETkhsN2N3XzZmcjFFRVlULThBVDNmcFdTa2plV1R4MzZlOV94OWNFUWREWmdaQXJjMWlfTDdIQjU2dmdKZXpiVzB6Z0RGVjlaanh0YjZJMjFZX09kdEtVTGVGVm1Mb3RhT2F4YkxnTlhzTFNmMkdHdU9vbUJwMjNURHZsZlg5ZmNtbVlESFlucUhIOEU?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNYTBuYlZuRDRpWjlOYURHNVh0OF9rQS1qQjY4WS1RcEFsc1Z6ZlBKeEpWdDFUU0M2RXhfN3N5aUFldXlUaHhyWDlLYjA0dDlZdlpaYjNLWV9MSFJLb1RvZ0pKMlVwNDJmWGpBa3ZIOE1uaWxDbTRfa200bjJUN3VQUHF3YVdaX2Q5ZTVpbGVUZ0R5RnFTRW1BcmlVUWFYc3RwdWtxS1BZekJGdHpDNkRsYVg1b2JvT29pbl9Ba3I2ZVNuZjNVMXFydlNnYXhETTVNMXBZZtIB2gFBVV95cUxQM2N6ZUVKeDBmUWVvUVhIMHhBRWZkRVlJbzI0ckRkSXhndTlEb3N5VWt5MFdfN0pQbXJSWkpYMkVRbnJ4UkRXUkhIVDJ0d3NOSW1MblVXVmJibWFYSndkWU1rQkpmTVdya1NGdnN3X1JabGFrdGI4LWpNQlFRSGlCY1FsMW5IRDIzaTlvQ1E4RkJUVHoxYi1fQWNPLUZkRnpzb1pYcUVSQ3RMREpGVTJnaWJkUWlwNWNJYUg2VmZWS3NHRUlJc2lwV0Q5VkRxbXBzcVZYU0lhNkxQUQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5peUlTQkd3czE3NUV3SnlKblZFajdJYy1mQ1FPbnNJeldwQWtZUWZ5YS1pUXB4R1dpTXZ2TEFzMUtoRmUzNWU3VEY0M0RTNHNpY3JzcHFUSzVBSlVkWFFTSFFkZmkyWVdKRF9lSDRGU0J3ZmpjX2c?oc=5
- https://news.google.com/rss/articles/CBMibkFVX3lxTE1tMzFyeWNabGt6LTUyWEFxZEVubjdoUzA4SXlHalFoUFdfTUFpa3JuME55ZFI2RHYzTk9qUlB2alJTT0pVcXVySmtvTFgtUmVwVFlOczFKMXdXdzUybEhncTJCRXU3T0NIbWtuVXRn?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPS2VzeEludEIzb3VTZEZxN1FweE5zaDMtSjJNU0N4SEJ2eVJRRG1MZlk4ajNYMGxWdDdhOHYyYXVCNkJndlZydEhBa0t1S2Y4dXlNbVNwem1DSUhycDl2b1FaSGpJdlgwRms1X0djZ2VQZ3RoQkZnWmhSdlFKWC1yejktaWExTGhvMUFQVF9yR05MN1Q5eGxVY1Rn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
