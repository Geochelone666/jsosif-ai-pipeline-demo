# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:36:29.908379+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 10 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 142.1900 |
| Return 1D (%) | -1.6667 |
| Return 1W (%) | 1.4122 |
| Return 1M (%) | 3.5314 |
| Return YTD (%) | 2.0892 |
| Return 1Y (%) | -0.5301 |
| Annualized volatility (%) | 22.1012 |
| Beta vs SPY | -0.1630 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.0619 |
| Downside deviation (rf=0, %) | 14.8534 |
| Sortino (rf=0) | 0.0922 |
| Historical VaR 95% (1D, %) | 2.2257 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1108 |
| Tracking error vs SPY (%) | 28.0682 |
| P/E (trailing) | 17.85 |
| P/B | 8.68 |
| EV/EBITDA | 12.24 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.51 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.68 |
| MA50 | 135.0006 |
| Close vs MA50 (%) | 5.3255 |
| MA200 | 142.8243 |
| Close vs MA200 (%) | -0.4441 |
| RSI (14, Wilder) | 54.4974 |
| MACD (12,26) | 1.9282 |
| MACD signal (9) | 2.2227 |
| MACD histogram | -0.2945 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 142.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6667 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.4122 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.5314 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.0892 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.5301 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1012 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8534 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0922 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2257 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1108 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.0682 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1630 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0619 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.5106 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.6774 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.8478 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.4974 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2945 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.3255 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.4441 -> Slightly below the moving-average trend level.

## TAILWINDS

### PepsiCo: A Defensive 'Buy' In A Market Sell-Off (NASDAQ:PEP)
- Summary: Defensive buy recommendation amid market sell-off signals resilience.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmtpWWdERFlMcFNZOTJ3eFhBNUFpSEZTVWhPczBpS3p5RUJyZGFZYV9LYUxDb1RtajhzOFRqZDJVQmRYbzA0M3lCVjAwY182NDZEaTlNMndiUEg1dFEzUEpRdXVESVZUWEF6blEtTHdRdlE5RnJIemtWRXQyR2lLNmN6SlVUS2dyRktJb2JB?oc=5>

### PepsiCo, Inc. (PEP) latest stock news and headlines
- Summary: Latest updates on PepsiCo’s stock performance and market sentiment.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiV0FVX3lxTE9Lb3hKZjVkQ2hZMXdwYlkyeTF0Rnp5bHlpLVEwV1pDaDhkV3doY2FRM0dWQWFpUXNSWVN2MTBwcld4MVJRVlk5Mm5RNmZwRzhMTW14a1l4RQ?oc=5>

### Is PepsiCo Stock Ready For Rising Input Costs?
- Summary: Analysis of PepsiCo’s resilience to increasing input costs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5>

### PepsiCo: A 4% Dividend Yield, Discounted Valuation, And Early Signs Of Recovery
- Summary: PepsiCo offers attractive dividend yield and shows recovery signs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5>

### Here's How Many PepsiCo Shares You'd Need for $1,000 a Year in Dividends
- Summary: Calculates shares required for $1,000 annual dividend income.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNM0V6dl85WkpxbVgweHpVaEtvQWRLR1NFLWtQTjNpU29yM2xfMTZvUmRVQXZrcmpPcll6QXBFbkwtZWNVaXgxYXNyUFd4b1pobFdWTUVlbDJ1ZGFDSkFiSGJmMEtYa2J0UXZOT2h6WUtualNUWUg1U1FpRkJXWmdKY1B2UE5VcG5FQ1NCMjZRcVpzbGxvbTdxZFFfVkRrbzR3bV9DVW81OHZFcHpLeC1YYjdFT25BUTRs?oc=5>

### How Is PepsiCo’s Stock Performance Compared to Other Consumer Stocks
- Summary: Comparison of PepsiCo’s stock performance with peers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5>

## HEADWINDS

### PepsiCo (PEP) Stock May Be 49% Undervalued Following Margin Concerns
- Summary: Margin concerns suggest potential downside, questioning valuation.
- Date: 2026-11-23 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQVUdmVlJzZ1hCcW1ubUtSVU5sUnpPTkNmUklJOHhRRG1DVV92MkZKVWd6YkVaU0lLTml2dmJ0b1pyZkpLSFVJYnpXcXE5T1hJSkVoQWlhQWxzWWlCS3AtOTNLdnkyaGNYVG5MMVBiSVZXWmYweXJubkFQcEhadDZOUGxmdGRXdm1vWHJOQU9JcXdydGs?oc=5>

### PepsiCo: Still Not Refreshing, Remains A Sell (NASDAQ:PEP)
- Summary: Negative outlook, recommending a sell due to lack of growth.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPRGlRbFpjUVZkM1B0Rk4wZVVLRlhuaVN6ZHZkY2tCT3ZiU3p1XzVBRG1KbWFiVEFHR19GSkpyOGlRYXF2blRfUEZ2QkZ2TXBPb1ZMZnFzOFFqUjVyaFRydks0QzRWbjI1MEhWbUpJakd1UFJ1Vi1GNnRBMjRmNG5RTFZJV0lRcnQ5LVlwUA?oc=5>

## CATALYSTS

### PepsiCo, Inc. $PEP Stock Sold by Worldquant Millennium Advisors LLC
- Summary: PepsiCo, Inc. $PEP Stock Sold by Worldquant Millennium Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMF85Njd5dEphMlpYRkk2Ri05VGk0aXR4WmIxVE9hV3UyMTBXNTU2UlhMemtxeXNJdUlwYVI1QnVqMXVnZldxTlF4RjdoMjhFZFNrT1RvZkZDclJwZWxnMzhycDNtOUh2SUI4V0piVkJhZVpRbTk4OVdVdmRpSnYzVGpielBldlVDaUVLWGdFa2dGVG41YzcxbDVibktjSWpCR1p6LVVRSkhncWlqLXJtaUhZZWNCZU0xV3FwdTd4Zm5ENW8?oc=5>

### PepsiCo: Valuation Improved, Growth Story Hasn't
- Summary: Valuation metrics have risen, yet growth prospects remain unchanged.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPMkVxaW0xSHp4YTJQdTVZS1JCSEluQjF4VnJQUUR4dnp5V0tBVWpRc192cXJUM0RiMXBlTFg0X3ppSDB1M2lmZl9WSkRJMlpsWWp0eE9DeE9uX043UGpBOXVCZ000SndXQlJvNHZsbTk0MGtoT3ZsZ1NlM1hPRjBsclZrZmdGZE9IWmdUcTNCTQ?oc=5>

### PepsiCo: A Dividend King With Little Room For Error
- Summary: PepsiCo maintains strong dividend stance, signaling stability and shareholder value.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNb2dYUUpLYWRlZkRWMWFKOER0Ql9faEFrRm1ORUdrUGc5UVM5SGFUeXlKU1hIbDVrNXNWWmhLY21TSUM4UUpJeDEyWTh4WjFoQVhPN3J3bFJUMEhFZk81WnpkQTNNSGVqSlFXNVA1OTJYczFBY3hTN0JSc2loTEJtalE3ekVuVzZ4d0hKRHhEYW1yY2dWQlE?oc=5>

### PepsiCo: 4.2% Dividend Yield Looks More Attractive As Volatility Returns (NASDAQ:PEP)
- Summary: PepsiCo’s dividend yield rises to 4.2%, making the stock more appealing amid market volatility.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdTh0WnU2YnM4N2xBM2E0aUJfbVltaGVEWmV0Z2M0aWpRQy1jVHZ6TDJLOFo0anVScHRtYUZUM2NqN1dEcGtfbS1NcXJVN2wyVW9jdjgyODlzRkdfWWJrd3FXNDZBbW80WU9wOGlLQlpmelF4SzU2MVp2M3V2V2UzZkQ1UzZPYWY2MWxVWE5wUFVKV2Z1YkZsbEdmQlpiTjlXX3JIT3dfZi0zdmY1Y21NUUpjM2tuYnZ5WFZZ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.85** | **8.68** | **12.24** | **5.60** | **193,359,331,328.00 USD** | **-0.53** |
| KO | 28.10 | 10.97 | 25.27 | 7.40 | 409,777,700,864.00 USD | 34.70 |
| MNST | 38.41 | 8.40 | 26.63 | 16.70 | 82,704,875,520.00 USD | 13.00 |
| KDP | 30.95 | 1.84 | 16.07 | 70.60 | 49,052,852,224.00 USD | 26.15 |

Peers fetched as_of: 2026-11-30; PEP reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmtpWWdERFlMcFNZOTJ3eFhBNUFpSEZTVWhPczBpS3p5RUJyZGFZYV9LYUxDb1RtajhzOFRqZDJVQmRYbzA0M3lCVjAwY182NDZEaTlNMndiUEg1dFEzUEpRdXVESVZUWEF6blEtTHdRdlE5RnJIemtWRXQyR2lLNmN6SlVUS2dyRktJb2JB?oc=5
- https://news.google.com/rss/articles/CBMiV0FVX3lxTE9Lb3hKZjVkQ2hZMXdwYlkyeTF0Rnp5bHlpLVEwV1pDaDhkV3doY2FRM0dWQWFpUXNSWVN2MTBwcld4MVJRVlk5Mm5RNmZwRzhMTW14a1l4RQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNM0V6dl85WkpxbVgweHpVaEtvQWRLR1NFLWtQTjNpU29yM2xfMTZvUmRVQXZrcmpPcll6QXBFbkwtZWNVaXgxYXNyUFd4b1pobFdWTUVlbDJ1ZGFDSkFiSGJmMEtYa2J0UXZOT2h6WUtualNUWUg1U1FpRkJXWmdKY1B2UE5VcG5FQ1NCMjZRcVpzbGxvbTdxZFFfVkRrbzR3bV9DVW81OHZFcHpLeC1YYjdFT25BUTRs?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQVUdmVlJzZ1hCcW1ubUtSVU5sUnpPTkNmUklJOHhRRG1DVV92MkZKVWd6YkVaU0lLTml2dmJ0b1pyZkpLSFVJYnpXcXE5T1hJSkVoQWlhQWxzWWlCS3AtOTNLdnkyaGNYVG5MMVBiSVZXWmYweXJubkFQcEhadDZOUGxmdGRXdm1vWHJOQU9JcXdydGs?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPRGlRbFpjUVZkM1B0Rk4wZVVLRlhuaVN6ZHZkY2tCT3ZiU3p1XzVBRG1KbWFiVEFHR19GSkpyOGlRYXF2blRfUEZ2QkZ2TXBPb1ZMZnFzOFFqUjVyaFRydks0QzRWbjI1MEhWbUpJakd1UFJ1Vi1GNnRBMjRmNG5RTFZJV0lRcnQ5LVlwUA?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMF85Njd5dEphMlpYRkk2Ri05VGk0aXR4WmIxVE9hV3UyMTBXNTU2UlhMemtxeXNJdUlwYVI1QnVqMXVnZldxTlF4RjdoMjhFZFNrT1RvZkZDclJwZWxnMzhycDNtOUh2SUI4V0piVkJhZVpRbTk4OVdVdmRpSnYzVGpielBldlVDaUVLWGdFa2dGVG41YzcxbDVibktjSWpCR1p6LVVRSkhncWlqLXJtaUhZZWNCZU0xV3FwdTd4Zm5ENW8?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPMkVxaW0xSHp4YTJQdTVZS1JCSEluQjF4VnJQUUR4dnp5V0tBVWpRc192cXJUM0RiMXBlTFg0X3ppSDB1M2lmZl9WSkRJMlpsWWp0eE9DeE9uX043UGpBOXVCZ000SndXQlJvNHZsbTk0MGtoT3ZsZ1NlM1hPRjBsclZrZmdGZE9IWmdUcTNCTQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNb2dYUUpLYWRlZkRWMWFKOER0Ql9faEFrRm1ORUdrUGc5UVM5SGFUeXlKU1hIbDVrNXNWWmhLY21TSUM4UUpJeDEyWTh4WjFoQVhPN3J3bFJUMEhFZk81WnpkQTNNSGVqSlFXNVA1OTJYczFBY3hTN0JSc2loTEJtalE3ekVuVzZ4d0hKRHhEYW1yY2dWQlE?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdTh0WnU2YnM4N2xBM2E0aUJfbVltaGVEWmV0Z2M0aWpRQy1jVHZ6TDJLOFo0anVScHRtYUZUM2NqN1dEcGtfbS1NcXJVN2wyVW9jdjgyODlzRkdfWWJrd3FXNDZBbW80WU9wOGlLQlpmelF4SzU2MVp2M3V2V2UzZkQ1UzZPYWY2MWxVWE5wUFVKV2Z1YkZsbEdmQlpiTjlXX3JIT3dfZi0zdmY1Y21NUUpjM2tuYnZ5WFZZ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
