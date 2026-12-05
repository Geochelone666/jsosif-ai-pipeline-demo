# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:09:32.059015+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 6, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 11 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 256.6300 |
| Return 1D (%) | 2.7753 |
| Return 1W (%) | 6.1156 |
| Return 1M (%) | -2.8910 |
| Return YTD (%) | -1.5955 |
| Return 1Y (%) | -1.9754 |
| Annualized volatility (%) | 50.9308 |
| Beta vs SPY | -0.0492 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.2162 |
| Downside deviation (rf=0, %) | 35.5723 |
| Sortino (rf=0) | 0.3095 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0146 |
| Tracking error vs SPY (%) | 53.3305 |
| P/E (trailing) | 18.41 |
| P/B | 4.84 |
| EV/EBITDA | 11.46 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 16.15 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.05 |
| MA50 | 230.6232 |
| Close vs MA50 (%) | 11.2767 |
| MA200 | 187.8989 |
| Close vs MA200 (%) | 36.5787 |
| RSI (14, Wilder) | 60.6000 |
| MACD (12,26) | 2.1358 |
| MACD signal (9) | 1.4795 |
| MACD histogram | 0.6563 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 256.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7753 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.1156 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.8910 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.5955 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.9754 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.9308 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.5723 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3095 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0146 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 53.3305 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0492 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2162 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.1539 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.0478 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.4096 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.6000 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6563 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.2767 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 36.5787 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Summary: Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5>

### ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Summary: ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5>

### Accenture PLC Stock (ACN) Moved Up by 4.43% on Dec 4: What Investors Need To Know
- Summary: Accenture PLC Stock (ACN) Moved Up by 4.43% on Dec 4: What Investors Need To Know
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQWE1uT2paWk1HYnNISG8zYmtUVEY4eHZ1Q05YcmIzYXFzUl9zX3BZTjV6NnhCWU05amxYdjBBcVdOM3BncDdjQTJ4T1pFQ3o3OF8tQmlGXzdCS2EtU2RJMUoxZVZQLTZZQkU0OEhtUEdNZ2pnTTNOQVJzWk9KY3o2MG9SWlo3TmVrclE?oc=5>

### 5 Green Days In A Row: Accenture Stock Is Up 11%
- Summary: Accenture shares rose 11% over five consecutive days, indicating strong short‑term momentum.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPTWUtSTJtUUN1b0R0QTFsVGxkeFVSbXJWUFdnYWhaOGs4QVFBdTNETkZITjNLSHdNSVB2QTRZclM4V24zNDBkM29nZlZSRjBwa29kUW1IdFBsaDEyMjZPbTAtXzRfekd3a0JrcXNvaFlYWDR3emZ0OG1XMzlUelk4VHZROUVvbnZMSHRfd1JaUGtQSW5oU2dTQjdBQWFpczYtNzZXd3lEc05wdw?oc=5>

### Accenture and Jio to Establish a New Business to Bring Autonomy to Enterprises Worldwide
- Summary: Accenture partners with Jio to launch a new business focused on enterprise autonomy solutions.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQS2ZCTHZtbExJVU5VS1BITDNoNGd1bWJfYWRNRVh6UUw0UG84YkMwSzEwTzVUTHU1b0FVYndkbjYwLVd4YVp2eTFtS2hHeFJPOUFPckJ6NF9WMmJuNWJZWkN5cVhCOHZTaGRJelZCWXhUb2V6YUVTb3o0aVJlMGRsWUZQTy1INmVPNmQyQUhXdktJNzJRbm5ERFl5T09aRm9OblFVVF9BdVhBRG94WGt2eVNRN1BoYmpiS1Q1Yg?oc=5>

## HEADWINDS

### Accenture (NYSE:ACN) Edges Lower Pre-Market Today With the IAV Acquisition and a December Earnings Date in Focus
- Summary: Accenture (NYSE:ACN) Edges Lower Pre-Market Today With the IAV Acquisition and a December Earnings Date in Focus
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxOcGZmWFREcGNKbFJTNFVFcnRscXVaLVVFeDFJTHcyNWNuYTFGc291dzJtcnZ4SUx6a1RPNU9JWV9NRVBBZDZic0x0WnJEaXRkalBLVUlULXRwdW5kb2NpY1EtUnFQNUNPNFlWLVBsaFRKc3Q0NlUtWlhoeVJhWUtkRmM3R1NWNlFsYU9CTE1OUVlTS3hrVm9qSEZBRGRLZEdlTWVVdXFQbDUtRUxDVnAxOE5oTVZxYUNIaFpGSmF6ckVGYlVKb1NEZnczc29TX1NHNl92Z2pZTUdLaTlyR25fMVhR?oc=5>

## CATALYSTS

### Accenture gets price target lift at Citi on hopes of continued momentum (ACN:NYSE)
- Summary: Accenture gets price target lift at Citi on hopes of continued momentum (ACN:NYSE)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxONWg1QWpFekdlaUdDeEtDXzR3TVdwRjZpZUVXSjVEdnJ0NUkydjIydG9MYk1tM25lVkN2VGFDTGF1S0R2czBycXA4VGQtT25xUk1oQmNfblpkanVuN0ZFMWVlVFpKVDA4UjctaGYybDJVTVAwUm9kZmtRZThaRExtNVdXcGdBTi1lSUlUbXVTaGUyZzVJeW9GLV9tLUpJUHR0RkFuNWNiZEw4WFVmN2c?oc=5>

### Accenture Stock What Changed After Its Jio AI Venture Launch
- Summary: Accenture Stock What Changed After Its Jio AI Venture Launch
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPVENPU1Qzd1hLdHNlLXlWdl9hWVppLXFCMHhiUWk5ZDBWYTV3NnpCazAyS1V6X3VYc3YtS1BlR2VyOU9nU0NlVEdKcWRTUGxpVEtJNTVqOFNCWWJKZ01xWEEzcmpQUmQ3XzdXVVpUdjhjYlRRbjVoczNMaF9mbnZjM3BCMGtZS1oyRFoyY21zOWVGUGh4YU5lV0IxMEhINHRVTlRzS3F0eTE1RVhucjFzcDBDTlJYc0g2Nm56UEpkd04xbDDSAcgBQVVfeXFMTWo4Z0NXb0RQSnI1RGRtVEhTcjdkT0w0SHdvMXIySWdLSUtJYVlwbS1VOTI5LXBxdE1XVFhZaVp2UERjYUhjbXJzU0xZek51OWp3a2Y3T2pWS1Awc3EzMVdQelVVelA0Rk1kOG1YbXRYUy1NaDJaTWdhREpWeVFyYjZweXVMb25aMzF5MWhVclltZGxQQjh1MWk0eGg4dC1jTnlnWUdwTWFPUkktaXZrRG50ZWFaOEVaMHN3Umx4ZlpFN0o2X25ONmU?oc=5>

### Accenture Bets On AI Engineering As IAV Targets New Industries
- Summary: Accenture partners with IAV to expand AI engineering into new sectors.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5>

### Accenture (NYSE:ACN) Announces IAV Stake, Reports Fiscal 2026 Results and Issues Fiscal 2027 Outlook: Stock Draws Trading Attention
- Summary: Accenture reports FY2026 results, issues FY2027 outlook, and announces stake in IAV.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxQTFFvc0d3RDhiVW9lN2RSZjlMbkU3blMwOUd0eGdNVjQ4WTNUXzhkZnA0RmdMbDlCU04taDMwTlctZDl4SHhkSy1TV3VBbUhNMURRUDJkeUxjZXBtY3RNbTJ5OU1UTWJjR3R2cW1UanROOV9NODMzelVHWl80cW11MkE0UVp4a3BlTmk3WkhXNDJ5VWphNXItTmVFSDdXSmw5bUVoOGpXUUVOTGNTTy1iMUJwa2dsSnNXM2xzSkhVZjFaVUY0b0IxVGR3TmpOckFBUUNvZzVuei1YNXJsQVZjRmp0VmN1VkR2b09MUWlZTVktdWdi?oc=5>

### Accenture's new federal data capability draws on more than 600 cleared engineers
- Summary: Accenture launches federal data capability leveraging 600+ cleared engineers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5>

### Volkswagen and Accenture plan to expand IAV’s AI engineering work beyond cars.
- Summary: Accenture and Volkswagen collaborate to broaden IAV AI engineering beyond automotive.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5>

### Accenture to Announce First-Quarter Fiscal 2027 Results
- Summary: Upcoming earnings release may affect stock valuation.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQZktDX1l6T1pYeHBXUkF4MDNTaUIybUtjamowcERNdENJS1hkX2Rhdk51aElIajgyNU1VTllfY1dxRGhXY0pWUTJ2dUtQV3lsSXJlSm5uejVHX0VMaGQ5S1FKVFJVbFYySWRpTUFfN1ZBQk51ZG9fa2pJRlB2TUZtQUptTDZBZXJjVHQtRjdUbXlvVDh6eEVLSVpZZWxKLTQ?oc=5>

## RISKS

### How Far Could Accenture Stock Fall If Its Prices Keep Slipping?
- Summary: Speculation on potential further decline in Accenture stock price.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **18.41** | **4.84** | **11.46** | **6.20** | **151,600,955,392.00 USD** | **-1.98** |
| IBM | 23.43 | 7.20 | 18.79 | 4.70 | 255,759,138,816.00 USD | -9.73 |
| CTSH | 12.05 | 2.01 | 7.33 | 4.60 | 29,512,947,712.00 USD | -15.75 |
| INFY | 15.99 | 10.15 | 20.80 | 1.40 | 52,456,046,592.00 USD | -27.67 |

Peers fetched as_of: 2026-12-04; ACN reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQWE1uT2paWk1HYnNISG8zYmtUVEY4eHZ1Q05YcmIzYXFzUl9zX3BZTjV6NnhCWU05amxYdjBBcVdOM3BncDdjQTJ4T1pFQ3o3OF8tQmlGXzdCS2EtU2RJMUoxZVZQLTZZQkU0OEhtUEdNZ2pnTTNOQVJzWk9KY3o2MG9SWlo3TmVrclE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPTWUtSTJtUUN1b0R0QTFsVGxkeFVSbXJWUFdnYWhaOGs4QVFBdTNETkZITjNLSHdNSVB2QTRZclM4V24zNDBkM29nZlZSRjBwa29kUW1IdFBsaDEyMjZPbTAtXzRfekd3a0JrcXNvaFlYWDR3emZ0OG1XMzlUelk4VHZROUVvbnZMSHRfd1JaUGtQSW5oU2dTQjdBQWFpczYtNzZXd3lEc05wdw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQS2ZCTHZtbExJVU5VS1BITDNoNGd1bWJfYWRNRVh6UUw0UG84YkMwSzEwTzVUTHU1b0FVYndkbjYwLVd4YVp2eTFtS2hHeFJPOUFPckJ6NF9WMmJuNWJZWkN5cVhCOHZTaGRJelZCWXhUb2V6YUVTb3o0aVJlMGRsWUZQTy1INmVPNmQyQUhXdktJNzJRbm5ERFl5T09aRm9OblFVVF9BdVhBRG94WGt2eVNRN1BoYmpiS1Q1Yg?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOcGZmWFREcGNKbFJTNFVFcnRscXVaLVVFeDFJTHcyNWNuYTFGc291dzJtcnZ4SUx6a1RPNU9JWV9NRVBBZDZic0x0WnJEaXRkalBLVUlULXRwdW5kb2NpY1EtUnFQNUNPNFlWLVBsaFRKc3Q0NlUtWlhoeVJhWUtkRmM3R1NWNlFsYU9CTE1OUVlTS3hrVm9qSEZBRGRLZEdlTWVVdXFQbDUtRUxDVnAxOE5oTVZxYUNIaFpGSmF6ckVGYlVKb1NEZnczc29TX1NHNl92Z2pZTUdLaTlyR25fMVhR?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxONWg1QWpFekdlaUdDeEtDXzR3TVdwRjZpZUVXSjVEdnJ0NUkydjIydG9MYk1tM25lVkN2VGFDTGF1S0R2czBycXA4VGQtT25xUk1oQmNfblpkanVuN0ZFMWVlVFpKVDA4UjctaGYybDJVTVAwUm9kZmtRZThaRExtNVdXcGdBTi1lSUlUbXVTaGUyZzVJeW9GLV9tLUpJUHR0RkFuNWNiZEw4WFVmN2c?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPVENPU1Qzd1hLdHNlLXlWdl9hWVppLXFCMHhiUWk5ZDBWYTV3NnpCazAyS1V6X3VYc3YtS1BlR2VyOU9nU0NlVEdKcWRTUGxpVEtJNTVqOFNCWWJKZ01xWEEzcmpQUmQ3XzdXVVpUdjhjYlRRbjVoczNMaF9mbnZjM3BCMGtZS1oyRFoyY21zOWVGUGh4YU5lV0IxMEhINHRVTlRzS3F0eTE1RVhucjFzcDBDTlJYc0g2Nm56UEpkd04xbDDSAcgBQVVfeXFMTWo4Z0NXb0RQSnI1RGRtVEhTcjdkT0w0SHdvMXIySWdLSUtJYVlwbS1VOTI5LXBxdE1XVFhZaVp2UERjYUhjbXJzU0xZek51OWp3a2Y3T2pWS1Awc3EzMVdQelVVelA0Rk1kOG1YbXRYUy1NaDJaTWdhREpWeVFyYjZweXVMb25aMzF5MWhVclltZGxQQjh1MWk0eGg4dC1jTnlnWUdwTWFPUkktaXZrRG50ZWFaOEVaMHN3Umx4ZlpFN0o2X25ONmU?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQTFFvc0d3RDhiVW9lN2RSZjlMbkU3blMwOUd0eGdNVjQ4WTNUXzhkZnA0RmdMbDlCU04taDMwTlctZDl4SHhkSy1TV3VBbUhNMURRUDJkeUxjZXBtY3RNbTJ5OU1UTWJjR3R2cW1UanROOV9NODMzelVHWl80cW11MkE0UVp4a3BlTmk3WkhXNDJ5VWphNXItTmVFSDdXSmw5bUVoOGpXUUVOTGNTTy1iMUJwa2dsSnNXM2xzSkhVZjFaVUY0b0IxVGR3TmpOckFBUUNvZzVuei1YNXJsQVZjRmp0VmN1VkR2b09MUWlZTVktdWdi?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQZktDX1l6T1pYeHBXUkF4MDNTaUIybUtjamowcERNdENJS1hkX2Rhdk51aElIajgyNU1VTllfY1dxRGhXY0pWUTJ2dUtQV3lsSXJlSm5uejVHX0VMaGQ5S1FKVFJVbFYySWRpTUFfN1ZBQk51ZG9fa2pJRlB2TUZtQUptTDZBZXJjVHQtRjdUbXlvVDh6eEVLSVpZZWxKLTQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
