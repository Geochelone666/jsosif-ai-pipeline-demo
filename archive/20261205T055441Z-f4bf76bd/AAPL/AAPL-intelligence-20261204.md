# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:08:54.991795+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 345.8700 |
| Return 1D (%) | -0.2825 |
| Return 1W (%) | -3.5338 |
| Return 1M (%) | -0.9663 |
| Return YTD (%) | 27.6668 |
| Return 1Y (%) | 23.6462 |
| Annualized volatility (%) | 24.9388 |
| Beta vs SPY | 0.5630 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.9794 |
| Downside deviation (rf=0, %) | 17.0337 |
| Sortino (rf=0) | 1.4340 |
| Historical VaR 95% (1D, %) | 2.0034 |
| Historical ES 95% (1D, %) | 3.4742 |
| Correlation vs SPY | 0.3407 |
| Tracking error vs SPY (%) | 24.3570 |
| P/E (trailing) | 38.64 |
| P/B | 44.84 |
| EV/EBITDA | 29.53 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.71 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.10 |
| MA50 | 344.5209 |
| Close vs MA50 (%) | 0.3916 |
| MA200 | 306.6071 |
| Close vs MA200 (%) | 12.8056 |
| RSI (14, Wilder) | 46.9494 |
| MACD (12,26) | 1.5384 |
| MACD signal (9) | 2.6297 |
| MACD histogram | -1.0913 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 345.8700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2825 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.5338 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.9663 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 27.6668 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.6462 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 24.9388 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.0337 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4340 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.4742 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3407 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3570 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5630 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9794 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.7134 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1021 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.6447 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.9494 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0913 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.3916 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.8056 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple (AAPL) Stock Rises 0.43% on Wednesday, Up 3.4% in a Month
- Summary: Apple (AAPL) Stock Rises 0.43% on Wednesday, Up 3.4% in a Month
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPbmdqRGQ1YVdvX09wdndyRU1lZVlhRGFXZDc1Q0czdlFFd3l5MUFOVngtSXNXVXBwSU9nek9JbUJGVDlBR2tzNkpISnp3cnB0M21CZ2ViXzlMUzIzN1lTdkRjLXJ0NUYwX1JIM3o4WjVDN1NHb2ZKXzhXUEJWTTNyRTNvcHRUTjg1UUs0R0RBaFQtNjBlUzNQTk1hVmlIdw?oc=5>

### Apple: The Most Expensive Safe Haven In Big Tech
- Summary: Highlights Apple as a premium safe-haven investment.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOT2VIdklnTktWUzRYZXdoZk1hOGx5aktZSGRCMDN5LWVyal9PZWdCZGlSTGFiV2RUQi1VcEhvLTg3eGZmRVJvODNxSVhXSjRUOGpHVkZPck1uUmxNLTRUNHBVODV0UXM0S2luUEZ2RUNnSEZMMllqVVBraS04RHU1bjVocVlzdHMtdWNpRW1lTmM3QQ?oc=5>

### Apple Explores Selling Hardware Through AI Chatbots
- Summary: Apple considers AI chatbots for hardware sales.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQMGpFTDNONGV2SThyQ1pPb1VXalpWeVh1QWJVSi1BS2xoVGhtMzVhVVBMLXdtU0MySENFZ1BPM3R4WDU5MlRzdTlWc2drV213UjZwSGlaQm8teE9ZcHE1S0l0TlBjX1Rla0VXVXdZZXFtLW9jNGVzalVwTGJ0ZXpkVUlFVjdsdTNfX0dqZ3NDc2dab1l6TUxxUG40UEhkay1ET21RTDl3Zw?oc=5>

### Apple eyes AI chatbots as a new channel to sell its products - report (AAPL:NASDAQ)
- Summary: Apple plans to use AI chatbots to promote product sales, expanding its sales channels.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQbWZrbnl6SXgtWjV3YURtRm5hQktxM01WajdWOTlHWFlaSFFPM1QzUjlpQk5YWHg5M0FKRW9TdVdCNkNwSWZtZHJqT3otRWd0N0cweUU3NktFUE9PUGo0QTNON0lpWEp4al9NLTRxc2tTVmdRTFMzU0tKQk5hNlhNYlhCOWd5SzR0X1FiWHlnU3hoTE9hWjkxdG5ZR1RUa1JQSXZReEpTbE1LeWc?oc=5>

### Rising AI App Adoption Drives High-Margin Services Growth for Apple (AAPL)
- Summary: AI app adoption boosts Apple’s high‑margin services, driving revenue growth.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxONm9EQXNVVXh4OV9wZy1uWENSTVBRTVp4eHRMWWdlUGV5UTJBOVVuWG5ReEVQaDBGcS1KLWRJNjREZ1k1YlFUU2lwR3ROSGR3Rml3ZDh2Qk1QeEdBS3N0NjVzZzhQVm01Z1owdEJadTRJNGZvQkFXMXVyM1RjMFB3NHBDODh6WDdhczlLUUVhLTBKRzBw?oc=5>

## HEADWINDS

### Apple: Margin Pressure And High Memory Costs Are Temporary (NASDAQ:AAPL)
- Summary: Apple faces temporary margin pressure due to high memory costs.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnZueTNJWDB4RjZkdFpEYVNHTjMxcXc1VWQ2SjdFMk54bWtPLW02bU0tUHVyMlFSNk9WVlhNdG0wb3J1eXBUdXVDajUtTHpETEJxOTJDT25PVFlNTm9nOWNzal96ZWRkLUl3MkZ1THAydkZuLURrWExhT0hxV29Nci1CbVhZUXRvaTljaTRRQmRha2ZTYlBhM0luRUIwc28?oc=5>

### Apple (NASDAQ:AAPL) Stock Edges Lower Pre-Market Today: What Is Behind the Escalating OpenAI Legal Dispute?
- Summary: Apple's stock dips amid escalating OpenAI legal dispute.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOWVRBc1BWQUxleVpVVld2ZXFfREVIakNMbFNFY0Q0WmY5bTU2MGlZXzBNenpBMGRrNHNla0I2cGlQWEVXNldUNmd0dkRncmVDWS1ramFGaWZYcnprOWRJQkNBOFBaWWI2YWQtM0hiQVBqQm53U0ViOVJuemVhZEdnWk9OcWc2dlF4U21mRWpXbGdBdTAxZ2k4eWNlYU5WX1dhVWl4SWxlWV9XMklCQW1udWV0UWJQcDVDSVBwa3RLTVJOSGlNTThveDhmVlNmMTJXX1piVEU3YmQ?oc=5>

### Apple overturns $502M UK patent payment order in Optis dispute (AAPL:NASDAQ)
- Summary: Apple won a legal battle, overturning a $502M UK patent payment order in the Optis dispute.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNSUJSSml0MkFtZ2EwSE92Qzk5Q21iOHk5c1RTdWFrU2pPZ04wN1VTYVpESnhTZXFwcWlmaS1HWUJYVTFUUVJhYnBhNnRSLVlWRVRrZy1FLVFfZDQ3SzJPZTBpbzZwcDJKa0tJaHVTNDl4RXRyWTBFUFRPZEhrRGNTY09MMHI4ZmlTeWtjd1NCeG9yNi1HUGkxV1JRa1AtTUFr?oc=5>

### Apple (AAPL) Stock Could Be 31% Overvalued Following Encryption Push
- Summary: Apple’s stock may be overvalued due to encryption push, posing a valuation risk.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5>

## CATALYSTS

### Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Summary: Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5>

### Apple (AAPL) Stock Price Prediction: Apple Holds Above Key Trend Support as Analysts Reassess Post-Earnings
- Summary: Analysts reassess post‑earnings, predicting Apple’s stock stays above key support.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMjRsNVdvbDZUeVE1WTJtU3R3R2hWX1BJcWxLMEE3bWIycFgtc2dSdGNKN0RNWEhzLWtPOF9DZDFhOXRmbGlWWWtQajF4VHcybGIxbTJ5ZzloRWFtODYyNDZJeTlYSXZGMnNCQUFSODBCWTg0anNRd2NEem5Ta1dYQnBJLTd1UzdoSk9ZZm5YYzdHVXQyOC1jZG5YNA?oc=5>

### Apple (AAPL) legal chief Jennifer Newstead sold 2,398 shares at $350.93 each under a trading plan.
- Summary: Apple's legal chief sold 2,398 shares under a trading plan, indicating insider activity.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQLVdYLVlNRmRGRm5tWUtvcWlRRUNSVWU1VHVZQTJpM3lyc2lJaXBDZ0dRbnNvWWN5QmlJTkRWV0NLQ3Q1eEtvYW94ZjhteXNNSjM1aXY4SUE0M2tZMUFBMkYtWU9KV2xIMmE3anpKN21QdTEzMnY5cG9ZSzRLSEUtS2RubS1saEd5VWVocklILUVVaGxyZjJpVEFENHRiY0tNWmVlQ0VB?oc=5>

### Apple Inc. $AAPL Stock: Alta Advisers Ltd Boosts Stake
- Summary: Alta Advisers Ltd increased its Apple holdings, signaling confidence in the company’s future.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQLVA4YkxkM3B6YnpySVZ2dkdWcmtkSkNEdUYtUjZFRzRGRjhMODNwbmJ3bWYxRUpHZ2U2WnlPRFpRaEo2dEE4MEpxaVRaX3FPTVptampNbFpwZVZTNTMyV3Utb01lSm9nZ0Q0NXhFRFQ5aXBQRmVvUVl2cXg4RnhSaWVYQkJQMWNnUUxySmRTWFp1WUg5NkZsbzRzVENsY1BMeGw5UFdyZl9OZWl6MXpJOWFB?oc=5>

### Apple (AAPL) Stock Hits New 52-Week High
- Summary: Apple shares reach a new 52‑week peak, indicating strong investor confidence and potential bullish momentum.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5>

### Apple (AAPL) Stock Price Prediction: Bulls Have Momentum, but Apple Is Pressing Into Resistance
- Summary: Analysts predict continued bullish trend for Apple, though resistance levels may slow short‑term gains.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEp2bUcteXUtMU9US3FrQW9Qb3l0a3cyOGZjWlRYbnFrVWMzNTBMQS1uX1poNnBVUFlWNXh0S0hsYUViRDZSclkwX3BXT3IwVE94SE5Hb20tbVNLd1VQaFoyY29lcEdSdHBHdWgxM3UtV0tDTlQ2d0lJbXd2djhUeHdrUkFmUVFlU3JKenBVYVoxVU5zbE44?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.64** | **44.84** | **29.53** | **11.70** | **5,026,245,771,264.00 USD** | **23.65** |
| MSFT | 23.49 | 7.10 | 16.58 | 18.80 | 3,341,787,594,752.00 USD | -5.64 |
| GOOGL | 14.80 | 5.32 | 18.39 | 24.70 | 3,508,584,841,216.00 USD | -9.91 |
| SONY | 19.60 | 2.84 | 0.30 | 10.30 | 152,762,400,768.00 USD | -7.14 |

Peers fetched as_of: 2026-12-04; AAPL reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxPbmdqRGQ1YVdvX09wdndyRU1lZVlhRGFXZDc1Q0czdlFFd3l5MUFOVngtSXNXVXBwSU9nek9JbUJGVDlBR2tzNkpISnp3cnB0M21CZ2ViXzlMUzIzN1lTdkRjLXJ0NUYwX1JIM3o4WjVDN1NHb2ZKXzhXUEJWTTNyRTNvcHRUTjg1UUs0R0RBaFQtNjBlUzNQTk1hVmlIdw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOT2VIdklnTktWUzRYZXdoZk1hOGx5aktZSGRCMDN5LWVyal9PZWdCZGlSTGFiV2RUQi1VcEhvLTg3eGZmRVJvODNxSVhXSjRUOGpHVkZPck1uUmxNLTRUNHBVODV0UXM0S2luUEZ2RUNnSEZMMllqVVBraS04RHU1bjVocVlzdHMtdWNpRW1lTmM3QQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQMGpFTDNONGV2SThyQ1pPb1VXalpWeVh1QWJVSi1BS2xoVGhtMzVhVVBMLXdtU0MySENFZ1BPM3R4WDU5MlRzdTlWc2drV213UjZwSGlaQm8teE9ZcHE1S0l0TlBjX1Rla0VXVXdZZXFtLW9jNGVzalVwTGJ0ZXpkVUlFVjdsdTNfX0dqZ3NDc2dab1l6TUxxUG40UEhkay1ET21RTDl3Zw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQbWZrbnl6SXgtWjV3YURtRm5hQktxM01WajdWOTlHWFlaSFFPM1QzUjlpQk5YWHg5M0FKRW9TdVdCNkNwSWZtZHJqT3otRWd0N0cweUU3NktFUE9PUGo0QTNON0lpWEp4al9NLTRxc2tTVmdRTFMzU0tKQk5hNlhNYlhCOWd5SzR0X1FiWHlnU3hoTE9hWjkxdG5ZR1RUa1JQSXZReEpTbE1LeWc?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxONm9EQXNVVXh4OV9wZy1uWENSTVBRTVp4eHRMWWdlUGV5UTJBOVVuWG5ReEVQaDBGcS1KLWRJNjREZ1k1YlFUU2lwR3ROSGR3Rml3ZDh2Qk1QeEdBS3N0NjVzZzhQVm01Z1owdEJadTRJNGZvQkFXMXVyM1RjMFB3NHBDODh6WDdhczlLUUVhLTBKRzBw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnZueTNJWDB4RjZkdFpEYVNHTjMxcXc1VWQ2SjdFMk54bWtPLW02bU0tUHVyMlFSNk9WVlhNdG0wb3J1eXBUdXVDajUtTHpETEJxOTJDT25PVFlNTm9nOWNzal96ZWRkLUl3MkZ1THAydkZuLURrWExhT0hxV29Nci1CbVhZUXRvaTljaTRRQmRha2ZTYlBhM0luRUIwc28?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOWVRBc1BWQUxleVpVVld2ZXFfREVIakNMbFNFY0Q0WmY5bTU2MGlZXzBNenpBMGRrNHNla0I2cGlQWEVXNldUNmd0dkRncmVDWS1ramFGaWZYcnprOWRJQkNBOFBaWWI2YWQtM0hiQVBqQm53U0ViOVJuemVhZEdnWk9OcWc2dlF4U21mRWpXbGdBdTAxZ2k4eWNlYU5WX1dhVWl4SWxlWV9XMklCQW1udWV0UWJQcDVDSVBwa3RLTVJOSGlNTThveDhmVlNmMTJXX1piVEU3YmQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNSUJSSml0MkFtZ2EwSE92Qzk5Q21iOHk5c1RTdWFrU2pPZ04wN1VTYVpESnhTZXFwcWlmaS1HWUJYVTFUUVJhYnBhNnRSLVlWRVRrZy1FLVFfZDQ3SzJPZTBpbzZwcDJKa0tJaHVTNDl4RXRyWTBFUFRPZEhrRGNTY09MMHI4ZmlTeWtjd1NCeG9yNi1HUGkxV1JRa1AtTUFr?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMjRsNVdvbDZUeVE1WTJtU3R3R2hWX1BJcWxLMEE3bWIycFgtc2dSdGNKN0RNWEhzLWtPOF9DZDFhOXRmbGlWWWtQajF4VHcybGIxbTJ5ZzloRWFtODYyNDZJeTlYSXZGMnNCQUFSODBCWTg0anNRd2NEem5Ta1dYQnBJLTd1UzdoSk9ZZm5YYzdHVXQyOC1jZG5YNA?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQLVdYLVlNRmRGRm5tWUtvcWlRRUNSVWU1VHVZQTJpM3lyc2lJaXBDZ0dRbnNvWWN5QmlJTkRWV0NLQ3Q1eEtvYW94ZjhteXNNSjM1aXY4SUE0M2tZMUFBMkYtWU9KV2xIMmE3anpKN21QdTEzMnY5cG9ZSzRLSEUtS2RubS1saEd5VWVocklILUVVaGxyZjJpVEFENHRiY0tNWmVlQ0VB?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQLVA4YkxkM3B6YnpySVZ2dkdWcmtkSkNEdUYtUjZFRzRGRjhMODNwbmJ3bWYxRUpHZ2U2WnlPRFpRaEo2dEE4MEpxaVRaX3FPTVptampNbFpwZVZTNTMyV3Utb01lSm9nZ0Q0NXhFRFQ5aXBQRmVvUVl2cXg4RnhSaWVYQkJQMWNnUUxySmRTWFp1WUg5NkZsbzRzVENsY1BMeGw5UFdyZl9OZWl6MXpJOWFB?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEp2bUcteXUtMU9US3FrQW9Qb3l0a3cyOGZjWlRYbnFrVWMzNTBMQS1uX1poNnBVUFlWNXh0S0hsYUViRDZSclkwX3BXT3IwVE94SE5Hb20tbVNLd1VQaFoyY29lcEdSdHBHdWgxM3UtV0tDTlQ2d0lJbXd2djhUeHdrUkFmUVFlU3JKenBVYVoxVU5zbE44?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
