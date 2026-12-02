# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:10:16.365530+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 10 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 31.58%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.2800 |
| Return 1D (%) | -0.6400 |
| Return 1W (%) | -0.9812 |
| Return 1M (%) | 2.8688 |
| Return YTD (%) | 1.4358 |
| Return 1Y (%) | -1.6757 |
| Annualized volatility (%) | 22.0664 |
| Beta vs SPY | -0.1648 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.0327 |
| Downside deviation (rf=0, %) | 14.8377 |
| Sortino (rf=0) | 0.0486 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1122 |
| Tracking error vs SPY (%) | 28.0493 |
| P/E (trailing) | 17.97 |
| P/B | 8.68 |
| EV/EBITDA | 12.18 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.52 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.68 |
| MA50 | 135.2344 |
| Close vs MA50 (%) | 4.4705 |
| MA200 | 142.7255 |
| Close vs MA200 (%) | -1.0128 |
| RSI (14, Wilder) | 52.3852 |
| MACD (12,26) | 1.7105 |
| MACD signal (9) | 2.1202 |
| MACD histogram | -0.4098 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6400 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.9812 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8688 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.4358 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.6757 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0664 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8377 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0486 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1122 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.0493 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1648 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0327 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.5158 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.6760 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.9664 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.3852 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4098 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.4705 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.0128 -> Slightly below the moving-average trend level.

## TAILWINDS

### How Is PepsiCo’s Stock Performance Compared to Other Consumer Stocks
- Summary: Comparison of PepsiCo’s stock performance with peers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5>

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

### PepsiCo: A Defensive 'Buy' In A Market Sell-Off (NASDAQ:PEP)
- Summary: Defensive buy recommendation amid market sell-off signals resilience.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmtpWWdERFlMcFNZOTJ3eFhBNUFpSEZTVWhPczBpS3p5RUJyZGFZYV9LYUxDb1RtajhzOFRqZDJVQmRYbzA0M3lCVjAwY182NDZEaTlNMndiUEg1dFEzUEpRdXVESVZUWEF6blEtTHdRdlE5RnJIemtWRXQyR2lLNmN6SlVUS2dyRktJb2JB?oc=5>

## HEADWINDS

### PepsiCo: Still Not Refreshing, Remains A Sell (NASDAQ:PEP)
- Summary: Negative outlook, recommending a sell due to lack of growth.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPRGlRbFpjUVZkM1B0Rk4wZVVLRlhuaVN6ZHZkY2tCT3ZiU3p1XzVBRG1KbWFiVEFHR19GSkpyOGlRYXF2blRfUEZ2QkZ2TXBPb1ZMZnFzOFFqUjVyaFRydks0QzRWbjI1MEhWbUpJakd1UFJ1Vi1GNnRBMjRmNG5RTFZJV0lRcnQ5LVlwUA?oc=5>

## CATALYSTS

### PepsiCo, Inc. $PEP Stock Sold by Worldquant Millennium Advisors LLC
- Summary: PepsiCo, Inc. $PEP Stock Sold by Worldquant Millennium Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMF85Njd5dEphMlpYRkk2Ri05VGk0aXR4WmIxVE9hV3UyMTBXNTU2UlhMemtxeXNJdUlwYVI1QnVqMXVnZldxTlF4RjdoMjhFZFNrT1RvZkZDclJwZWxnMzhycDNtOUh2SUI4V0piVkJhZVpRbTk4OVdVdmRpSnYzVGpielBldlVDaUVLWGdFa2dGVG41YzcxbDVibktjSWpCR1p6LVVRSkhncWlqLXJtaUhZZWNCZU0xV3FwdTd4Zm5ENW8?oc=5>

### PepsiCo: A Dividend King With Little Room For Error
- Summary: PepsiCo maintains strong dividend stance, signaling stability and shareholder value.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNb2dYUUpLYWRlZkRWMWFKOER0Ql9faEFrRm1ORUdrUGc5UVM5SGFUeXlKU1hIbDVrNXNWWmhLY21TSUM4UUpJeDEyWTh4WjFoQVhPN3J3bFJUMEhFZk81WnpkQTNNSGVqSlFXNVA1OTJYczFBY3hTN0JSc2loTEJtalE3ekVuVzZ4d0hKRHhEYW1yY2dWQlE?oc=5>

### PepsiCo: Valuation Improved, Growth Story Hasn't
- Summary: Valuation metrics have risen, yet growth prospects remain unchanged.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPMkVxaW0xSHp4YTJQdTVZS1JCSEluQjF4VnJQUUR4dnp5V0tBVWpRc192cXJUM0RiMXBlTFg0X3ppSDB1M2lmZl9WSkRJMlpsWWp0eE9DeE9uX043UGpBOXVCZ000SndXQlJvNHZsbTk0MGtoT3ZsZ1NlM1hPRjBsclZrZmdGZE9IWmdUcTNCTQ?oc=5>

### PepsiCo: 4.2% Dividend Yield Looks More Attractive As Volatility Returns (NASDAQ:PEP)
- Summary: PepsiCo’s dividend yield rises to 4.2%, making the stock more appealing amid market volatility.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdTh0WnU2YnM4N2xBM2E0aUJfbVltaGVEWmV0Z2M0aWpRQy1jVHZ6TDJLOFo0anVScHRtYUZUM2NqN1dEcGtfbS1NcXJVN2wyVW9jdjgyODlzRkdfWWJrd3FXNDZBbW80WU9wOGlLQlpmelF4SzU2MVp2M3V2V2UzZkQ1UzZPYWY2MWxVWE5wUFVKV2Z1YkZsbEdmQlpiTjlXX3JIT3dfZi0zdmY1Y21NUUpjM2tuYnZ5WFZZ?oc=5>

### Can PepsiCo's Cost-Cutting Drive Revive Stalled Profit Growth?
- Summary: PepsiCo plans cost reductions to boost future profitability.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNZm1GSklNeFFWVFFrX1A5VkRKbC1WRllKUlA4cXVkdHNUMXBndnNYakFTb3NnQUhxTWZ6M1hyamhsY2owRmEtWmxtVmRiSG1iVnlsV3plNmxiWnVKSnluYkhGaVVYSWxvMENoR1BaNjNXUjBMVmMxN2R6UFU4R2pKSkxfTlRKdFFZZDQ2dGxjWnVnVG1YY2RscVFxOW1wemlaNXVCVzBGRTBaWlJQVm5KT1ZKTExSMGM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.97** | **8.68** | **12.18** | **5.60** | **193,420,247,040.00 USD** | **-1.68** |
| KO | 27.99 | 10.92 | 24.78 | 7.40 | 408,250,548,224.00 USD | 33.90 |
| MNST | 39.86 | 8.72 | 26.69 | 16.70 | 85,827,117,056.00 USD | 11.81 |
| KDP | 31.39 | 1.88 | 16.14 | 70.60 | 50,187,804,672.00 USD | 26.01 |

Peers fetched as_of: 2026-12-01; PEP reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNM0V6dl85WkpxbVgweHpVaEtvQWRLR1NFLWtQTjNpU29yM2xfMTZvUmRVQXZrcmpPcll6QXBFbkwtZWNVaXgxYXNyUFd4b1pobFdWTUVlbDJ1ZGFDSkFiSGJmMEtYa2J0UXZOT2h6WUtualNUWUg1U1FpRkJXWmdKY1B2UE5VcG5FQ1NCMjZRcVpzbGxvbTdxZFFfVkRrbzR3bV9DVW81OHZFcHpLeC1YYjdFT25BUTRs?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmtpWWdERFlMcFNZOTJ3eFhBNUFpSEZTVWhPczBpS3p5RUJyZGFZYV9LYUxDb1RtajhzOFRqZDJVQmRYbzA0M3lCVjAwY182NDZEaTlNMndiUEg1dFEzUEpRdXVESVZUWEF6blEtTHdRdlE5RnJIemtWRXQyR2lLNmN6SlVUS2dyRktJb2JB?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPRGlRbFpjUVZkM1B0Rk4wZVVLRlhuaVN6ZHZkY2tCT3ZiU3p1XzVBRG1KbWFiVEFHR19GSkpyOGlRYXF2blRfUEZ2QkZ2TXBPb1ZMZnFzOFFqUjVyaFRydks0QzRWbjI1MEhWbUpJakd1UFJ1Vi1GNnRBMjRmNG5RTFZJV0lRcnQ5LVlwUA?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMF85Njd5dEphMlpYRkk2Ri05VGk0aXR4WmIxVE9hV3UyMTBXNTU2UlhMemtxeXNJdUlwYVI1QnVqMXVnZldxTlF4RjdoMjhFZFNrT1RvZkZDclJwZWxnMzhycDNtOUh2SUI4V0piVkJhZVpRbTk4OVdVdmRpSnYzVGpielBldlVDaUVLWGdFa2dGVG41YzcxbDVibktjSWpCR1p6LVVRSkhncWlqLXJtaUhZZWNCZU0xV3FwdTd4Zm5ENW8?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNb2dYUUpLYWRlZkRWMWFKOER0Ql9faEFrRm1ORUdrUGc5UVM5SGFUeXlKU1hIbDVrNXNWWmhLY21TSUM4UUpJeDEyWTh4WjFoQVhPN3J3bFJUMEhFZk81WnpkQTNNSGVqSlFXNVA1OTJYczFBY3hTN0JSc2loTEJtalE3ekVuVzZ4d0hKRHhEYW1yY2dWQlE?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPMkVxaW0xSHp4YTJQdTVZS1JCSEluQjF4VnJQUUR4dnp5V0tBVWpRc192cXJUM0RiMXBlTFg0X3ppSDB1M2lmZl9WSkRJMlpsWWp0eE9DeE9uX043UGpBOXVCZ000SndXQlJvNHZsbTk0MGtoT3ZsZ1NlM1hPRjBsclZrZmdGZE9IWmdUcTNCTQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdTh0WnU2YnM4N2xBM2E0aUJfbVltaGVEWmV0Z2M0aWpRQy1jVHZ6TDJLOFo0anVScHRtYUZUM2NqN1dEcGtfbS1NcXJVN2wyVW9jdjgyODlzRkdfWWJrd3FXNDZBbW80WU9wOGlLQlpmelF4SzU2MVp2M3V2V2UzZkQ1UzZPYWY2MWxVWE5wUFVKV2Z1YkZsbEdmQlpiTjlXX3JIT3dfZi0zdmY1Y21NUUpjM2tuYnZ5WFZZ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNZm1GSklNeFFWVFFrX1A5VkRKbC1WRllKUlA4cXVkdHNUMXBndnNYakFTb3NnQUhxTWZ6M1hyamhsY2owRmEtWmxtVmRiSG1iVnlsV3plNmxiWnVKSnluYkhGaVVYSWxvMENoR1BaNjNXUjBMVmMxN2R6UFU4R2pKSkxfTlRKdFFZZDQ2dGxjWnVnVG1YY2RscVFxOW1wemlaNXVCVzBGRTBaWlJQVm5KT1ZKTExSMGM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
