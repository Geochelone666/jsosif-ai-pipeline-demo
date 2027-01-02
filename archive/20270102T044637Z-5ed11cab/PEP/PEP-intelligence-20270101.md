# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T05:03:20.261686+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 5, 'ai': 6, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 10 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 26.32%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 139.2600 |
| Return 1D (%) | 0.3459 |
| Return 1W (%) | -1.8812 |
| Return 1M (%) | -1.0105 |
| Return YTD (%) | 1.0576 |
| Return 1Y (%) | 1.0576 |
| Annualized volatility (%) | 22.4248 |
| Beta vs SPY | -0.1153 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.1585 |
| Downside deviation (rf=0, %) | 15.0423 |
| Sortino (rf=0) | 0.2362 |
| Historical VaR 95% (1D, %) | 2.1996 |
| Historical ES 95% (1D, %) | 2.6966 |
| Correlation vs SPY | -0.0817 |
| Tracking error vs SPY (%) | 28.5218 |
| P/E (trailing) | 17.52 |
| P/B | 8.52 |
| EV/EBITDA | 12.03 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.28 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.77 |
| MA50 | 138.5467 |
| Close vs MA50 (%) | 0.5149 |
| MA200 | 139.1932 |
| Close vs MA200 (%) | 0.0480 |
| RSI (14, Wilder) | 51.3564 |
| MACD (12,26) | 0.5766 |
| MACD signal (9) | 0.3787 |
| MACD histogram | 0.1979 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 139.2600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3459 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8812 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.0105 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.0576 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.0576 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.4248 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.0423 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2362 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1996 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6966 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0817 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.5218 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1153 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1585 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2818 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.7658 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.5170 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.3564 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1979 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5149 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.0480 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Summary: PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNS1hIcE9xUjVMbjZYSFo0dkNBaXRnQVFXcmdxekpBNVJoSWt3bDY3VFV0eVNENUFTeE54QzdXN0V0aEJ4amtkVEM1OWR1bHZaZk5qcGQwT3JQNWliLThwQWhpZ2Y4eVgtbEdEa2NxX3Y5djFkUkpfWF9yOFdIRllNMV9NYVpWblY0aEJSa2RGbzQ3MTNIczQwblZ3OXpYblE?oc=5>

### PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Summary: PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5>

### PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Summary: PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5>

### PepsiCo (PEP) Sees a More Significant Dip Than Broader Market: Some Facts to Know
- Summary: PepsiCo shares fell more sharply than the broader market, indicating potential short-term downside pressure.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxNeG5ORVQydmthal9hNmVBZFI1R29QYl9oeUtkNDFPVkRfbHdJdllVSjVFbWZjb3laOGNqT1lZSkhrRmwwbzQ1bTc5QnI0YTZzSERNbDR4ZllPNDdiel9ZTmRRWWFyS2JRd3RySWJwaUhJb3h6WGo0dFQza0Z2ZmJIam1YczlsNzdTbDdRNG5PVHlxRW5ZSGp2VHFVSGJwVVNsMWlzRWxWQWVDRXotNUpjeDVnV0Y4OTBoX3NPYUlidEVzMTdSdkU1SDM5akNPMy16dDdjUVVYa2VFV0RyNHdEc0xqeURJU2QzSnc?oc=5>

## CATALYSTS

### PepsiCo or Cummins: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Summary: PepsiCo or Cummins: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWk9jdmVUYVNoYnNWd0RscFg0WVZ1Y0VMSDJ1dWxCT05TX3UwMVJSZnBnY2FUMlpVVUwtSGpleVE4MjBoN1lOeVV4bmd4VENxWnFobU1hdzF3NDk2VGlsSnZmRE9ZU3BRN3Z4R1FNTHZrbXYxZXJlenJDemJfYlVJVU1wVkpOekZpQlpJOWlFZS02ZjlIRkVHb1dR?oc=5>

### PepsiCo Has Raised Its Dividend for 54 Straight Years but Its Financial Cushion Is Getting Thinner
- Summary: PepsiCo Has Raised Its Dividend for 54 Straight Years but Its Financial Cushion Is Getting Thinner
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxQTUtQbzJWbnpyNDJfSTQ4dEFBZDh0ZUNNaDUxc0oxLWNRYjUyMkN5bHU3eXNOV0Z3cHR3WWR4dXdDTy1lSkJoSTdDc1hWdlJLRG1iUGdQNmY1NG5QZ0p4TVZud29Kb3VJZUh3VTRJVnFPcnlJN0tBZG9uOUFRdUJrVEx1aVQxajJKbjNJY01YQXkxWlN6VE5TWjZjR1d1ZlUyQjJka1ZpRUp4SE84cEtiRHZVZjV0V2EwanYwN0htazNYSmVadnczM05DcUUxZTMySE9Temw4UjZHWmhLYlRIdVEtaGhyaUNmRnBsXzY5S0hhQ2ZfckVZNDZzMmFfX0ozM2FXZHNxVzlwSktLLWs4?oc=5>

### Should You Buy PepsiCo Stock At A Discount?
- Summary: Guidance on buying PepsiCo shares at a discount.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5>

### Why PepsiCo Is One Of My Top Picks For A Flight To Safety In 2027 (NASDAQ:PEP)
- Summary: Analyst recommends PEP as a safe-haven pick for 2027, citing strong fundamentals and resilient demand.
- Date: 2026-12-31 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQcWdtSFp2YUFWRnhOSnhlT2lrUmNOZnphYldYTG03NjVWMkM5YWlBUHAtSHhBcHlQdVJUazNSNkNTLWgyUXRRSEJuMjdCS1JhTGxibVRsaHlHZE1DN3Ryb2dVWHVWc0xqTnBrc0ozdFpQUFo3VkdXOW1ZZF93alNwTm9rbXhuUnlzYURBY3dNaGE0Rm1tTkxrbFFNYTd2WEJkVlJKOUVqQmVDUQ?oc=5>

### Better Dividend Stock for Retirees: PepsiCo vs. Constellation Brands
- Summary: Dividend comparison between PepsiCo and Constellation Brands for retirees.
- Date: 2026-12-26 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5>

### PEP Stock Heads For Worst Month Since May: PepsiCo Commits $1B To Colombia Expansion, Targets Higher Prices Ahead Of Q3 Earnings
- Summary: PepsiCo commits $1B to Colombia expansion, targeting higher prices before Q3 earnings.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxOYXN4eFhFSTdPUGdSYUcyc2tuSXpqaE45RUVnYnpzc2dKWDFDUVhLY3RDckNDcU5vMFk5YWRxVnZGNW1PUFhmYXVoSGpUbGdYQk14SDNGSk5UV1JvSlN1ZWRXUkNrNnRSVEtJcjRlRnVDR1pETkZBdnplZ0tzOVdmaTVWbDQwYm50RXgxMkswTTJWYkl1RmEtWnBxNXZyVUhlUG1aa3pubkZmQk1TUTNKUWRNWHZveHJUQ2dyQkN2U1BzTGFmZzNqVk9iYzUzOWFEeFZkUUZXR1RTOGs2MVRwekM4VWhGRjhFc24zazlyaXBPMjZkdWxCMWFTM2xUbjRYekpxMGpmaXFDSmJMaktUNlpTdC1LWTFlVHpn?oc=5>

## RISKS

### Leaving PepsiCo? Its Stock Fell Nearly 19% Since February
- Summary: PEP shares dropped 19% since February, indicating potential downside risk for investors.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOUGN0QnNhY0FzaVBPdTBFRTdnMk1HVzNfOUlnT01tcTdEakRtMnRzTk13R1dhZUhMM240OVFnellLRmNkQ1Z1TUFEa0gyQnVrdFpmNFA2eWkwSUZFemg3T3FVRVNvX0xzNG9zVy1zSzN6eWk3eERONmlOQkNZcGpwRFkzMEtDSnpsLUFjVVhtRjJ2MUszM2RmdzRxUmhuYmlFb3Z6N29uRmxVZUxwdldTT3JYQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.52** | **8.52** | **12.03** | **5.60** | **189,775,314,944.00 USD** | **1.06** |
| KO | 27.34 | 10.73 | 24.60 | 7.40 | 401,109,352,448.00 USD | 36.72 |
| MNST | 39.86 | 8.72 | 27.60 | 16.70 | 85,836,898,304.00 USD | 14.39 |
| KDP | 29.74 | 1.77 | 15.79 | 70.60 | 47,125,569,536.00 USD | 21.61 |

Peers fetched as_of: 2027-01-01; PEP reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNS1hIcE9xUjVMbjZYSFo0dkNBaXRnQVFXcmdxekpBNVJoSWt3bDY3VFV0eVNENUFTeE54QzdXN0V0aEJ4amtkVEM1OWR1bHZaZk5qcGQwT3JQNWliLThwQWhpZ2Y4eVgtbEdEa2NxX3Y5djFkUkpfWF9yOFdIRllNMV9NYVpWblY0aEJSa2RGbzQ3MTNIczQwblZ3OXpYblE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxNeG5ORVQydmthal9hNmVBZFI1R29QYl9oeUtkNDFPVkRfbHdJdllVSjVFbWZjb3laOGNqT1lZSkhrRmwwbzQ1bTc5QnI0YTZzSERNbDR4ZllPNDdiel9ZTmRRWWFyS2JRd3RySWJwaUhJb3h6WGo0dFQza0Z2ZmJIam1YczlsNzdTbDdRNG5PVHlxRW5ZSGp2VHFVSGJwVVNsMWlzRWxWQWVDRXotNUpjeDVnV0Y4OTBoX3NPYUlidEVzMTdSdkU1SDM5akNPMy16dDdjUVVYa2VFV0RyNHdEc0xqeURJU2QzSnc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWk9jdmVUYVNoYnNWd0RscFg0WVZ1Y0VMSDJ1dWxCT05TX3UwMVJSZnBnY2FUMlpVVUwtSGpleVE4MjBoN1lOeVV4bmd4VENxWnFobU1hdzF3NDk2VGlsSnZmRE9ZU3BRN3Z4R1FNTHZrbXYxZXJlenJDemJfYlVJVU1wVkpOekZpQlpJOWlFZS02ZjlIRkVHb1dR?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxQTUtQbzJWbnpyNDJfSTQ4dEFBZDh0ZUNNaDUxc0oxLWNRYjUyMkN5bHU3eXNOV0Z3cHR3WWR4dXdDTy1lSkJoSTdDc1hWdlJLRG1iUGdQNmY1NG5QZ0p4TVZud29Kb3VJZUh3VTRJVnFPcnlJN0tBZG9uOUFRdUJrVEx1aVQxajJKbjNJY01YQXkxWlN6VE5TWjZjR1d1ZlUyQjJka1ZpRUp4SE84cEtiRHZVZjV0V2EwanYwN0htazNYSmVadnczM05DcUUxZTMySE9Temw4UjZHWmhLYlRIdVEtaGhyaUNmRnBsXzY5S0hhQ2ZfckVZNDZzMmFfX0ozM2FXZHNxVzlwSktLLWs4?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQcWdtSFp2YUFWRnhOSnhlT2lrUmNOZnphYldYTG03NjVWMkM5YWlBUHAtSHhBcHlQdVJUazNSNkNTLWgyUXRRSEJuMjdCS1JhTGxibVRsaHlHZE1DN3Ryb2dVWHVWc0xqTnBrc0ozdFpQUFo3VkdXOW1ZZF93alNwTm9rbXhuUnlzYURBY3dNaGE0Rm1tTkxrbFFNYTd2WEJkVlJKOUVqQmVDUQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxOYXN4eFhFSTdPUGdSYUcyc2tuSXpqaE45RUVnYnpzc2dKWDFDUVhLY3RDckNDcU5vMFk5YWRxVnZGNW1PUFhmYXVoSGpUbGdYQk14SDNGSk5UV1JvSlN1ZWRXUkNrNnRSVEtJcjRlRnVDR1pETkZBdnplZ0tzOVdmaTVWbDQwYm50RXgxMkswTTJWYkl1RmEtWnBxNXZyVUhlUG1aa3pubkZmQk1TUTNKUWRNWHZveHJUQ2dyQkN2U1BzTGFmZzNqVk9iYzUzOWFEeFZkUUZXR1RTOGs2MVRwekM4VWhGRjhFc24zazlyaXBPMjZkdWxCMWFTM2xUbjRYekpxMGpmaXFDSmJMaktUNlpTdC1LWTFlVHpn?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOUGN0QnNhY0FzaVBPdTBFRTdnMk1HVzNfOUlnT01tcTdEakRtMnRzTk13R1dhZUhMM240OVFnellLRmNkQ1Z1TUFEa0gyQnVrdFpmNFA2eWkwSUZFemg3T3FVRVNvX0xzNG9zVy1zSzN6eWk3eERONmlOQkNZcGpwRFkzMEtDSnpsLUFjVVhtRjJ2MUszM2RmdzRxUmhuYmlFb3Z6N29uRmxVZUxwdldTT3JYQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
