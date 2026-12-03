# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:47:11.331237+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 14, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 350.9500 |
| Return 1D (%) | -0.0683 |
| Return 1W (%) | -1.3021 |
| Return 1M (%) | 3.8120 |
| Return YTD (%) | 29.5419 |
| Return 1Y (%) | 23.0555 |
| Annualized volatility (%) | 24.9515 |
| Beta vs SPY | 0.5648 |
| Max drawdown (%) | -13.7985 |
| Sharpe (rf=0) | 0.9598 |
| Downside deviation (rf=0, %) | 17.0495 |
| Sortino (rf=0) | 1.4046 |
| Historical VaR 95% (1D, %) | 2.0034 |
| Historical ES 95% (1D, %) | 3.4742 |
| Correlation vs SPY | 0.3399 |
| Tracking error vs SPY (%) | 24.3591 |
| P/E (trailing) | 38.62 |
| P/B | 44.97 |
| EV/EBITDA | 29.96 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.81 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.10 |
| MA50 | 344.1151 |
| Close vs MA50 (%) | 1.9862 |
| MA200 | 305.7615 |
| Close vs MA200 (%) | 14.7790 |
| RSI (14, Wilder) | 52.1708 |
| MACD (12,26) | 2.7130 |
| MACD signal (9) | 3.1002 |
| MACD histogram | -0.3872 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 350.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0683 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.3021 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.8120 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.5419 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.0555 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 24.9515 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.0495 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4046 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.4742 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3399 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3591 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5648 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.7985 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9598 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.8061 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0962 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.6247 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.1708 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3872 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.9862 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.7790 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple Inc. (AAPL) Stock Price, News, Quote & History
- Summary: Provides current stock price and historical data for Apple.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUkFVX3lxTE5TSWlVaERqVVBsb2hTVzZaa3l2bkpRTGZVT0lzaGo2TDNNRzVKMkttcFRXV2U1T1RDLVBLNktsRmxVcTNtbXpmTGFLUHdsT3VmR1E?oc=5>

### AAPL Stock Quote Price and Forecast
- Summary: Shows Apple’s current price and future projections.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTE00U3JoRzhkckt5aVFxb1NVNnBndWhrcDM5N0NqUzZGUk8xQk04OF9jVWRULXh2RmlJaGpTS1FJWEREaUlNUnhfSHk2cm53NllX?oc=5>

### Apple: The Most Expensive Safe Haven In Big Tech
- Summary: Highlights Apple as a premium safe-haven investment.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOT2VIdklnTktWUzRYZXdoZk1hOGx5aktZSGRCMDN5LWVyal9PZWdCZGlSTGFiV2RUQi1VcEhvLTg3eGZmRVJvODNxSVhXSjRUOGpHVkZPck1uUmxNLTRUNHBVODV0UXM0S2luUEZ2RUNnSEZMMllqVVBraS04RHU1bjVocVlzdHMtdWNpRW1lTmM3QQ?oc=5>

### Apple Inc. (AAPL) is Officially the #12 Stock Among Hedge Funds
- Summary: Lists Apple’s ranking among hedge fund holdings.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOVzdEVVVvNDVLX3ZMSEdCSWdSWE44bFBtY2hLOHAwMkNpRDdES29CcjV5RVFaenlEUUVoLV9HZGFHaGFWMHpvRGlUZHpkNnJFeWJxVUpXaHlHMWMyUnpEdHBEMk1tRmZPVVZpa3YtVklFczZfVEVQeGNwM2VNYXhSUGU1NlVxNkZ2ZHVSMGtIWFBRNl83MDBSeA?oc=5>

### Apple Explores Selling Hardware Through AI Chatbots
- Summary: Apple considers AI chatbots for hardware sales.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQMGpFTDNONGV2SThyQ1pPb1VXalpWeVh1QWJVSi1BS2xoVGhtMzVhVVBMLXdtU0MySENFZ1BPM3R4WDU5MlRzdTlWc2drV213UjZwSGlaQm8teE9ZcHE1S0l0TlBjX1Rla0VXVXdZZXFtLW9jNGVzalVwTGJ0ZXpkVUlFVjdsdTNfX0dqZ3NDc2dab1l6TUxxUG40UEhkay1ET21RTDl3Zw?oc=5>

### Apple eyes AI chatbots as a new channel to sell its products - report (AAPL:NASDAQ)
- Summary: Apple plans to use AI chatbots to promote product sales, expanding its sales channels.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQbWZrbnl6SXgtWjV3YURtRm5hQktxM01WajdWOTlHWFlaSFFPM1QzUjlpQk5YWHg5M0FKRW9TdVdCNkNwSWZtZHJqT3otRWd0N0cweUU3NktFUE9PUGo0QTNON0lpWEp4al9NLTRxc2tTVmdRTFMzU0tKQk5hNlhNYlhCOWd5SzR0X1FiWHlnU3hoTE9hWjkxdG5ZR1RUa1JQSXZReEpTbE1LeWc?oc=5>

## HEADWINDS

### AAPL Shares Slip After Apple Signs Siri AI News Deals with the Associated Press, CNN, and the BBC
- Summary: AAPL Shares Slip After Apple Signs Siri AI News Deals with the Associated Press, CNN, and the BBC
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOZDJFLThEU0xkeFRrZkhnTU1YeVc4VEhsQnM3aGNqYlhQSlhkZ2REdWhNNzRRTmNYT3dQUm5Oa19PbVlCYXNpS1ZSR2dGSVVqYlNlSlBmRUlEWDl6blRySDBDTkRTMk9mVVoyT0w2d1FRRVYxRkgwTkNramlNMzd5X0JFTThSVGE3X1c1ZnJ5dWFJdHV4ck4tcGpfbjY3d0stcU5PWkdIck5ZTmJBb0xzQTc5dEs5aDAwWlNVWGhNS1ZSOFB2ZFEw?oc=5>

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

## CATALYSTS

### Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Summary: Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5>

### Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Summary: Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5>

### Apple (AAPL) Stock Price Prediction: Apple Holds Above Key Trend Support as Analysts Reassess Post-Earnings
- Summary: Analysts reassess post‑earnings, predicting Apple’s stock stays above key support.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMjRsNVdvbDZUeVE1WTJtU3R3R2hWX1BJcWxLMEE3bWIycFgtc2dSdGNKN0RNWEhzLWtPOF9DZDFhOXRmbGlWWWtQajF4VHcybGIxbTJ5ZzloRWFtODYyNDZJeTlYSXZGMnNCQUFSODBCWTg0anNRd2NEem5Ta1dYQnBJLTd1UzdoSk9ZZm5YYzdHVXQyOC1jZG5YNA?oc=5>

### Apple (AAPL) Explores AI Shopping Platforms for Hardware Sales
- Summary: Apple explores AI‑driven shopping platforms to boost hardware sales.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNRWtQajU0VUVLV0h3a1Z6MkZ5dlBNek1sNVI1UmlnRThRQWFhVHFNSEF6QndTa0VRNXpfY1ljYzByTF9aMm50SlNpaW4yVE0xMW1aOFNJcUhwQWlYTTlGUHNVMkRxQnpNQ2tka2pCbDM3cl9iTGc4U2VRV3pZdkg1VGh5aTNrX1I3MWFya0pkYlhZNndlY1BJRGtLXzMzRzJP?oc=5>

### Apple Expands Product (RED) Lineup for World AIDS Day: AAPL Stoc
- Summary: Apple expands its Product (RED) lineup for World AIDS Day.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQazczZndQWnhyWktVOUU2MHRwZ0dIdHNKdTJTdEhkWXdqY3h1dEJ5Sm1uZkJiU0lkYmRyY3JrSXZVT1FmSDFnX2xHU3dQVm5PLWJ5dzd4OFhHLXZsRVBvNUI1S0djOHg2ZW85dDlka3JiQ0w4cldXN0twM2lUYjctdGt3QnQwbFB3R1EtQnFpUmk2dy0zbUVaM2xmWXgtS3NjS1g4Vy1sQmNIQTRSekVz?oc=5>

### ETFs Are Net Sellers of Apple (AAPL) on Nov. 30
- Summary: ETFs sold Apple shares on Nov. 30, indicating negative sentiment.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxONkdKT09MRFBCMm1aZk5xUTdJeU1Xc1RKRWRGV3hMejBWUVB5aUtzQTQzeHdIRkZ3U2RRLVpLTGhPNXo3TUU1eXVrX3dpZWlUWkhKTHhKTmZRNWd0czFzeWFZSFZ3Y2FOZXQwUzJwaFBpWDNrdUhMT1A2Z0VWcm5Jb1ZuQVp0MGlpb0Vv?oc=5>

## RISKS

### Apple (AAPL) Expands OpenAI Lawsuit, Alleges 481 Trade Secrets Were Stolen
- Summary: Apple (AAPL) Expands OpenAI Lawsuit, Alleges 481 Trade Secrets Were Stolen
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPNlIzdXU1Zmo3eFB5YURxanhmdDNFVmxTMWx2Z0YwcU1TVjRXNFRsTjN1N3E2eXB0NzNyTUwtTndTbEJxVmlUTU1mcmdINURxRHoxVFlHVkVsT09PSUVzTU1xNWlJZGpUNFBvZzY2ckNJSHc3UWZ2X0x4RDJwdjJEMW9yaXBqNGp6eTFDMUFDUG1FX1E2ZVRidVpZZTloYkRiZW9V?oc=5>

### Apple alleges OpenAI stole 481 trade secrets in talent raid (AAPL:NASDAQ)
- Summary: Apple accuses OpenAI of stealing trade secrets, raising legal risk.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPeXExeEN5bWZaS2lRVV9KcjBLOWxobDFzMnNpZjBZVjZTd250SGxHUlQwSzRjNHhpLVhiM29FaHowT3JCbFJ3QWpKZmVfRFUwdG9KU2V6X012WHlkdGtjYURhSGdlWUM4Z0hIbkdubDUwaXNjUWdTVmpTZGJ3d3BQblY2LU1ya1N1THlpU1JIODIwNmFjcmhXRlJRdHFXQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.62** | **44.97** | **29.96** | **11.70** | **5,040,487,530,496.00 USD** | **23.06** |
| MSFT | 24.38 | 7.37 | 17.20 | 18.80 | 3,468,849,577,984.00 USD | -1.94 |
| GOOGL | 15.13 | 5.44 | 18.80 | 24.70 | 3,586,282,487,808.00 USD | -7.42 |
| SONY | 19.72 | 2.85 | 0.30 | 10.30 | 153,982,468,096.00 USD | -5.18 |

Peers fetched as_of: 2026-12-02; AAPL reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiUkFVX3lxTE5TSWlVaERqVVBsb2hTVzZaa3l2bkpRTGZVT0lzaGo2TDNNRzVKMkttcFRXV2U1T1RDLVBLNktsRmxVcTNtbXpmTGFLUHdsT3VmR1E?oc=5
- https://news.google.com/rss/articles/CBMiUEFVX3lxTE00U3JoRzhkckt5aVFxb1NVNnBndWhrcDM5N0NqUzZGUk8xQk04OF9jVWRULXh2RmlJaGpTS1FJWEREaUlNUnhfSHk2cm53NllX?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOT2VIdklnTktWUzRYZXdoZk1hOGx5aktZSGRCMDN5LWVyal9PZWdCZGlSTGFiV2RUQi1VcEhvLTg3eGZmRVJvODNxSVhXSjRUOGpHVkZPck1uUmxNLTRUNHBVODV0UXM0S2luUEZ2RUNnSEZMMllqVVBraS04RHU1bjVocVlzdHMtdWNpRW1lTmM3QQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOVzdEVVVvNDVLX3ZMSEdCSWdSWE44bFBtY2hLOHAwMkNpRDdES29CcjV5RVFaenlEUUVoLV9HZGFHaGFWMHpvRGlUZHpkNnJFeWJxVUpXaHlHMWMyUnpEdHBEMk1tRmZPVVZpa3YtVklFczZfVEVQeGNwM2VNYXhSUGU1NlVxNkZ2ZHVSMGtIWFBRNl83MDBSeA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQMGpFTDNONGV2SThyQ1pPb1VXalpWeVh1QWJVSi1BS2xoVGhtMzVhVVBMLXdtU0MySENFZ1BPM3R4WDU5MlRzdTlWc2drV213UjZwSGlaQm8teE9ZcHE1S0l0TlBjX1Rla0VXVXdZZXFtLW9jNGVzalVwTGJ0ZXpkVUlFVjdsdTNfX0dqZ3NDc2dab1l6TUxxUG40UEhkay1ET21RTDl3Zw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQbWZrbnl6SXgtWjV3YURtRm5hQktxM01WajdWOTlHWFlaSFFPM1QzUjlpQk5YWHg5M0FKRW9TdVdCNkNwSWZtZHJqT3otRWd0N0cweUU3NktFUE9PUGo0QTNON0lpWEp4al9NLTRxc2tTVmdRTFMzU0tKQk5hNlhNYlhCOWd5SzR0X1FiWHlnU3hoTE9hWjkxdG5ZR1RUa1JQSXZReEpTbE1LeWc?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOZDJFLThEU0xkeFRrZkhnTU1YeVc4VEhsQnM3aGNqYlhQSlhkZ2REdWhNNzRRTmNYT3dQUm5Oa19PbVlCYXNpS1ZSR2dGSVVqYlNlSlBmRUlEWDl6blRySDBDTkRTMk9mVVoyT0w2d1FRRVYxRkgwTkNramlNMzd5X0JFTThSVGE3X1c1ZnJ5dWFJdHV4ck4tcGpfbjY3d0stcU5PWkdIck5ZTmJBb0xzQTc5dEs5aDAwWlNVWGhNS1ZSOFB2ZFEw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnZueTNJWDB4RjZkdFpEYVNHTjMxcXc1VWQ2SjdFMk54bWtPLW02bU0tUHVyMlFSNk9WVlhNdG0wb3J1eXBUdXVDajUtTHpETEJxOTJDT25PVFlNTm9nOWNzal96ZWRkLUl3MkZ1THAydkZuLURrWExhT0hxV29Nci1CbVhZUXRvaTljaTRRQmRha2ZTYlBhM0luRUIwc28?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOWVRBc1BWQUxleVpVVld2ZXFfREVIakNMbFNFY0Q0WmY5bTU2MGlZXzBNenpBMGRrNHNla0I2cGlQWEVXNldUNmd0dkRncmVDWS1ramFGaWZYcnprOWRJQkNBOFBaWWI2YWQtM0hiQVBqQm53U0ViOVJuemVhZEdnWk9OcWc2dlF4U21mRWpXbGdBdTAxZ2k4eWNlYU5WX1dhVWl4SWxlWV9XMklCQW1udWV0UWJQcDVDSVBwa3RLTVJOSGlNTThveDhmVlNmMTJXX1piVEU3YmQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNSUJSSml0MkFtZ2EwSE92Qzk5Q21iOHk5c1RTdWFrU2pPZ04wN1VTYVpESnhTZXFwcWlmaS1HWUJYVTFUUVJhYnBhNnRSLVlWRVRrZy1FLVFfZDQ3SzJPZTBpbzZwcDJKa0tJaHVTNDl4RXRyWTBFUFRPZEhrRGNTY09MMHI4ZmlTeWtjd1NCeG9yNi1HUGkxV1JRa1AtTUFr?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMjRsNVdvbDZUeVE1WTJtU3R3R2hWX1BJcWxLMEE3bWIycFgtc2dSdGNKN0RNWEhzLWtPOF9DZDFhOXRmbGlWWWtQajF4VHcybGIxbTJ5ZzloRWFtODYyNDZJeTlYSXZGMnNCQUFSODBCWTg0anNRd2NEem5Ta1dYQnBJLTd1UzdoSk9ZZm5YYzdHVXQyOC1jZG5YNA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNRWtQajU0VUVLV0h3a1Z6MkZ5dlBNek1sNVI1UmlnRThRQWFhVHFNSEF6QndTa0VRNXpfY1ljYzByTF9aMm50SlNpaW4yVE0xMW1aOFNJcUhwQWlYTTlGUHNVMkRxQnpNQ2tka2pCbDM3cl9iTGc4U2VRV3pZdkg1VGh5aTNrX1I3MWFya0pkYlhZNndlY1BJRGtLXzMzRzJP?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQazczZndQWnhyWktVOUU2MHRwZ0dIdHNKdTJTdEhkWXdqY3h1dEJ5Sm1uZkJiU0lkYmRyY3JrSXZVT1FmSDFnX2xHU3dQVm5PLWJ5dzd4OFhHLXZsRVBvNUI1S0djOHg2ZW85dDlka3JiQ0w4cldXN0twM2lUYjctdGt3QnQwbFB3R1EtQnFpUmk2dy0zbUVaM2xmWXgtS3NjS1g4Vy1sQmNIQTRSekVz?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxONkdKT09MRFBCMm1aZk5xUTdJeU1Xc1RKRWRGV3hMejBWUVB5aUtzQTQzeHdIRkZ3U2RRLVpLTGhPNXo3TUU1eXVrX3dpZWlUWkhKTHhKTmZRNWd0czFzeWFZSFZ3Y2FOZXQwUzJwaFBpWDNrdUhMT1A2Z0VWcm5Jb1ZuQVp0MGlpb0Vv?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPNlIzdXU1Zmo3eFB5YURxanhmdDNFVmxTMWx2Z0YwcU1TVjRXNFRsTjN1N3E2eXB0NzNyTUwtTndTbEJxVmlUTU1mcmdINURxRHoxVFlHVkVsT09PSUVzTU1xNWlJZGpUNFBvZzY2ckNJSHc3UWZ2X0x4RDJwdjJEMW9yaXBqNGp6eTFDMUFDUG1FX1E2ZVRidVpZZTloYkRiZW9V?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPeXExeEN5bWZaS2lRVV9KcjBLOWxobDFzMnNpZjBZVjZTd250SGxHUlQwSzRjNHhpLVhiM29FaHowT3JCbFJ3QWpKZmVfRFUwdG9KU2V6X012WHlkdGtjYURhSGdlWUM4Z0hIbkdubDUwaXNjUWdTVmpTZGJ3d3BQblY2LU1ya1N1THlpU1JIODIwNmFjcmhXRlJRdHFXQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
