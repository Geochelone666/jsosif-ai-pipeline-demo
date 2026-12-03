# BMO.TO Intelligence Report

- ticker: **BMO.TO**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/BMO.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BMO.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:49:52.262578+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/BMO.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 5 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 231.9100 |
| Return 1D (%) | 4.0608 |
| Return 1W (%) | 1.9026 |
| Return 1M (%) | -4.1813 |
| Return YTD (%) | 34.1732 |
| Return 1Y (%) | 36.0586 |
| Annualized volatility (%) | 20.5259 |
| Beta vs SPY | 0.7842 |
| Max drawdown (%) | -12.9757 |
| Sharpe (rf=0) | 1.6094 |
| Downside deviation (rf=0, %) | 13.9790 |
| Sortino (rf=0) | 2.3631 |
| Historical VaR 95% (1D, %) | 2.1035 |
| Historical ES 95% (1D, %) | 2.7378 |
| Correlation vs SPY | 0.5721 |
| Tracking error vs SPY (%) | 17.2902 |
| P/E (trailing) | 18.13 |
| P/B | 2.20 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 12.00 |
| Forward P/E (estimate) | 12.54 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 37.94 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | N/A |
| MA50 | 236.2386 |
| Close vs MA50 (%) | -1.8323 |
| MA200 | 224.8852 |
| Close vs MA200 (%) | 3.1237 |
| RSI (14, Wilder) | 47.6581 |
| MACD (12,26) | -3.4866 |
| MACD signal (9) | -2.6251 |
| MACD histogram | -0.8616 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BMO.TO': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 231.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.0608 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.9026 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.1813 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 34.1732 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 36.0586 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.5259 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.9790 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3631 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1035 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7378 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5721 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 17.2902 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7842 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.9757 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6094 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.5420 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.9380 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.1331 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.6581 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8616 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.8323 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.1237 -> Slightly above the moving-average trend level.

## TAILWINDS

### BMO Financial Group Increases Common Share Dividend by 6 cents from the prior quarter, up 6 percent from the prior year
- Summary: Dividend per share raised by 6 cents, 6% YoY, signaling stronger cash flow and shareholder return.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQNWt1X0QxTndwbUJUb1R4RGZHVmdnTmFjbFRKZ0p1emt2VEZHNGYtSi1SV0VQUVZZVmJKMHk1SUFhemVIOGUtN1V5UWFlWDUzemowN05kTlRmdGtJVFNxWXEwc24wRmd3bFloUGZCeG53cFFJR2p3aDd3bWpKTTFvWmNJdnA0U05DSEFFbWl3?oc=5>

### BMO Reports Higher Fiscal 2026 Earnings and Returns
- Summary: Fiscal 2026 earnings beat expectations, indicating robust profitability and potential for future growth.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPYVl0RU00bzdzM2ViODFiT3phek8zMWQ2TXl4MGlCZzlwczJKVHlNaTdtaDhrWFpVTGtUVUZRM0JMRWlySlR6U1ZMMmo0QkFDeDlrNVE3Y0pIRjIxRTRCRXI0Nmx4VldJWnp2U2cwZU40cHdLS1dOUklXUjZ1RnZIS09aYjRFNkcyX2l6anBfSVRrUUQyUzlfOENBVVpzNGo5NldncU5R?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Bank of Montreal (TSX:BMO) Could Be 13% Undervalued After Earnings Beat And Dividend Rise
- Summary: BMO beat earnings expectations and raised its dividend, suggesting potential undervaluation and positive outlook.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQcW16bGlpMHFnTWx0UnVEZnBGMk5XV2h3ZkU5NXFCMm9lbWs1cDAwTVo0VVdodVA2alRnZTdmZVN0QzhGMFd5NjViVXVtWTVCWEhFd3FUNWtQZjZ6NU0tQXR5RVJWYmJ3TmlESy1SaTUzbkQ1dGtXQ0QxUUZJSUdWNDJSeXNCVlNNakc5LXdhbEoxYS1SbG9z?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BMO.TO** | **18.13** | **2.20** | **N/A** | **12.00** | **158,936,956,928.00 CAD** | **36.06** |
| RY.TO | 16.87 | 2.77 | N/A | 8.90 | 370,376,507,392.00 CAD | 27.30 |
| TD.TO | 17.18 | 2.12 | N/A | 11.50 | 262,082,854,912.00 CAD | 45.51 |
| BNS.TO | 15.68 | 1.68 | N/A | -8.60 | 145,140,727,808.00 CAD | 26.20 |

Peers fetched as_of: 2026-12-02; BMO.TO reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-02
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMijgFBVV95cUxQNWt1X0QxTndwbUJUb1R4RGZHVmdnTmFjbFRKZ0p1emt2VEZHNGYtSi1SV0VQUVZZVmJKMHk1SUFhemVIOGUtN1V5UWFlWDUzemowN05kTlRmdGtJVFNxWXEwc24wRmd3bFloUGZCeG53cFFJR2p3aDd3bWpKTTFvWmNJdnA0U05DSEFFbWl3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPYVl0RU00bzdzM2ViODFiT3phek8zMWQ2TXl4MGlCZzlwczJKVHlNaTdtaDhrWFpVTGtUVUZRM0JMRWlySlR6U1ZMMmo0QkFDeDlrNVE3Y0pIRjIxRTRCRXI0Nmx4VldJWnp2U2cwZU40cHdLS1dOUklXUjZ1RnZIS09aYjRFNkcyX2l6anBfSVRrUUQyUzlfOENBVVpzNGo5NldncU5R?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQcW16bGlpMHFnTWx0UnVEZnBGMk5XV2h3ZkU5NXFCMm9lbWs1cDAwTVo0VVdodVA2alRnZTdmZVN0QzhGMFd5NjViVXVtWTVCWEhFd3FUNWtQZjZ6NU0tQXR5RVJWYmJ3TmlESy1SaTUzbkQ1dGtXQ0QxUUZJSUdWNDJSeXNCVlNNakc5LXdhbEoxYS1SbG9z?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
