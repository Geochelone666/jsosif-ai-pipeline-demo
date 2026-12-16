# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:14:51.586283+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.5500 |
| Return 1D (%) | 0.0888 |
| Return 1W (%) | -1.8712 |
| Return 1M (%) | 1.6682 |
| Return YTD (%) | -4.8876 |
| Return 1Y (%) | -3.8815 |
| Annualized volatility (%) | 28.8351 |
| Beta vs SPY | -0.3138 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.0458 |
| Downside deviation (rf=0, %) | 21.9980 |
| Sortino (rf=0) | 0.0600 |
| Historical VaR 95% (1D, %) | 2.8611 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1680 |
| Tracking error vs SPY (%) | 34.9168 |
| P/E (trailing) | 12.05 |
| P/B | 1.41 |
| EV/EBITDA | 7.36 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.60 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.96 |
| MA50 | 22.4499 |
| Close vs MA50 (%) | 0.4459 |
| MA200 | 23.9809 |
| Close vs MA200 (%) | -5.9668 |
| RSI (14, Wilder) | 49.3338 |
| MACD (12,26) | 0.0553 |
| MACD signal (9) | 0.0820 |
| MACD histogram | -0.0268 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0888 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8712 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.6682 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.8876 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.8815 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8351 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9980 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0600 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8611 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1680 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9168 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3138 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0458 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.6047 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.9626 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.0541 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.3338 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0268 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.4459 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.9668 -> Clearly below the moving-average trend level.

## TAILWINDS

### AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Summary: AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPTjhzR09pYjZjX05uWnYxQThtSFEwZWxIRlhNSkdwcUpPaWU5SWpMcW5KQmlRamtIaThqTmthM253NkZoQVBWUjNWOUh2ZzNwcHd2UEhyNzVwT1JneDBkR1dnSHYycnBYMXFFSy1NRXhVbnZtZGJtbVo0b3BtRktLWmEtTWxUbWhzbTFCeUYyWjlMTDQ?oc=5>

## HEADWINDS

### AT&T stock sinks despite improved outlook and shareholder return plan
- Summary: AT&T stock sinks despite improved outlook and shareholder return plan
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5>

## CATALYSTS

### AT&T Declares Dividends on Common and Preferred Shares
- Summary: AT&T Declares Dividends on Common and Preferred Shares
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDdFZWdEMVZMVDFSeWRjUVlsZEJMSnNVOEhOaUROT1R0X1M1c05iMXFiZ0lpaEVfN1NtaXBKSjZqcVRSc0lNd19TcjN2WjA1YlFaTkQtc3VaN1BUekVwbUlaU3BrUFlYQndmMVhBUUE4Y21BMXI2R1BYQmdpWFF5UWFiTEhYbnNTY2pGeXU0Tzh6TlRpSDF2eElOQVA?oc=5>

### AT&T or Constellation Brands: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Summary: AT&T or Constellation Brands: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPZE9MQXFfMUJnT1NPYW52V01NRUF4dUxGY1k3WHNWa1FDMVdXZ3pEcUpSMzNEeXJ1MmVTMnMwNi1COG9KQ2JjY1FCUEZQaFdCOXFPeTBfT3BIRkREakhhRVM3SzVyeGVsRzBfZmhrNGN2ck5kTGQtZEVrT1BJQlUyQzE0NWtSQkZzaUp4TTdwSEx2ZW5IN1R3M0gwUzVoSU5lX3A4LUZVTWhnZE1yMldjYTRpTWtFQ2hhcEVwLXJ3?oc=5>

### AT&T (T) Stock Drops Despite Market Gains: Important Facts to Note
- Summary: AT&T shares fell despite broader market gains, indicating potential concerns among investors.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5>

### 2027 Telecom Dividends: AT&T Offers Stronger Cushion Than Verizon (NYSE:T) (NYSE:VZ)
- Summary: AT&T signals stronger dividend cushion for 2027.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOMlE2VVlEbnJTZkt2bllEQkRfNnJ6MjctYmhObEI3SWVXb3g0dWJSVlJDMDZodDJPYXl4cHdPbEtqWkNxS3hkSVFSeHJ6ckZDcEh0N1BWUnN2d3FXeXVRTzZKbTRXSUxwRGg3WnY5SGk5RWJEaUx0NWlrMndQNWdPVzdLcENFQzA2NlVwSlItaHlvQTd0N2hrZ0ZLaGVCblFONEp0eFZUb0V1Nmg1WFE?oc=5>

### AT&T (T) Stock Still Looks Undervalued As Its 80% Run Continues
- Summary: Analyst notes continued undervaluation, suggesting potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPQjVHOW1hYnZtQ2hwMWFOTktPRnE1bm56QWxqSzJtbUhJbWVNczh5bFg3dFg3ZEhDMmZBNHRJY0x4U081cXdhcWZQbGk0WTRkR1RaUVoxOENoSHkyUUVhZVltaUN1c0xYM0dZaG8zX1lVNDlXRUJxSDBHeUQ0Ymk5amtZdktsS3ZyQ1gwRHlhVQ?oc=5>

### T Stock Falls 3% Overnight: AT&T Sees A Strong Q4 For Phone And Internet Additions, But One Fiber Metric Has Bears Watching
- Summary: Stock drops 3% as Q4 phone and internet additions are strong, but a fiber metric concerns investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOUVZoLUEtcEtIYVNnamlnN2F3dWRNVTNsUnNlSXB0czRZa2VqUFBuQzYtVF91aTRhVHhia0dFZDhvYmJ1WEFYUmtiMktZMjVHZjNEV1d3bEJ5NXI5b0h2ZE1mZmlYTzdsSWpvaUR4RTJHM3dJTXdnWGluMWRzZ3ZfZmZZUjVkN0s4Q2RJcUxTYmVjRFpq?oc=5>

### Here is What to Know Beyond Why AT&T Inc. (T) is a Trending Stock
- Summary: Overview of factors contributing to AT&T's current popularity among investors.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5>

### What Could Go Wrong For AT&T Stock?
- Summary: Analysis of potential risks to AT&T’s stock performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5>

### Friday’s Biggest Dividend Stock Calls From Wall Street: AT&T, Caterpillar, Costco and More
- Summary: Wall Street highlights AT&T as a top dividend stock, signaling investor confidence in its payout stability.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxPT0pVMkl2dUVsOUV3R1lvOXNhZktpWVd0RXVUcVF6a0xTRDZVTUtoQnFJdFlsNVpNOUh2MXZZVlNpRGRTeFNFWG5TQjd0X2tYQl9JcUdkMTFfaFNpWTFpS0NOMVpoY25ackRjWGU1aHFKOFJuTE1pN0xHOTRNNVR5bjBWM1JWUjRZeVZTZjJCOGJqZ21PSTRrT3o2d1ZzUXZ1VHRJVVUzZUZDUXM4YUtlS3pZd3RKUVBPcHBVcUc3VWNhRVBKLVMtcw?oc=5>

### Stock Market Today, Dec. 8: AT&T Holds Steady After Raising 2026 Adjusted EBITDA Growth Outlook
- Summary: AT&T raises 2026 EBITDA outlook, keeping stock steady.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5>

### AT&T, AST SpaceMobile test voice calls switching between satellite, ground networks (T:NYSE)
- Summary: AT&T and SpaceMobile pilot seamless voice switching between satellite and ground networks.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5>

### AT&T’s McAtee II Has 2,784 Shares Withheld for Taxes
- Summary: AT&T executive McAtee II has 2,784 shares withheld for taxes, indicating a personal tax event.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPNFJtcGg5b2lNQnR5UDNTTFE0dU1ac2R6MkMxUkkxdmFueTJrQ0UtNmViU2lnd2xRc3BZUTFpSUlQNk1mOXdnVWRiWkRtaGdsalZ3NFVmMWc0MW1sYVpfMGhYd3piVjU5dDBwc3hXUElZN2l2TFZKcWotdmVjdlE5QXJleHhWb0xObV9TaUc0VmUyMEZoN1Z4QWZtN2FJY2w1?oc=5>

### AT&T CTO Legg Has 1,713 Shares Withheld for Taxes
- Summary: AT&T CTO Legg has 1,713 shares withheld for taxes, a personal tax event.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOVWltOW4zSkdrSzdWR0RSWXhKaW0zSGZsZ0dQNmZwbGdNbUtodU1BcXhtdlUydzVRbTJFeGtUaThyRzY3NjVPbWlPaFU5dUh3VGpRb1JsbDJTUm5fWVpEUUVVV0pUdG14THlpQ2swT29HdTNkZFR4Z3NXNVZFM1lvNlFHZ1E4WmllUXQzUlcxZWJaaHBOQlYxTkREQ1Y5dk04?oc=5>

### AT&T (T) Stock Moves -1.11%: What You Should Know
- Summary: Shares fell 1.11% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE9kQ3Z4R1F3ZHJrWFp0VHoxM01mRkQ1RmE4czU0UmhvaDBMdkhMcVhzYnBWNVlzZjZUYTFCTDRmU1VTT2hGVDhDT2thak1GZ3JvZGxpSjZRVXNGVnZQZVlTQ1FiOFRvQjd3RUZUY2ZFbHFhcllZeTE3Yk5RcXpyUXc?oc=5>

## RISKS

### AT&T Inc. 5.625% Global Notes due 2067 Insider Trading Activity
- Summary: Insider trading noted on notes due 2067, raising debt maturity concerns.
- Date: 2026-12-15 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOVVZPTmVGQ0JXRUNrQnIwZWVOVjBtNWI4U0VabjVIZDhHaEZIeHpPLXV1UWdrX21vSTFzVG15bGRPWHZrU0p5Sy1wWHBYMUoyUmt4cnpfSS1VU1pqTERvVmt0ZS16WkJMZmFUa3JFbHU1X3F2Q2pIbFRqOXZ6Wkhfb3BzenFMM0tvTkFrUjlkcmlqRVcxT043aFFBMTdud1BjM05LSmFndWMweFJxeHVWSXhxZ2VDdF9yc0xXTXZDamc0Mkl2eVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.05** | **1.41** | **7.36** | **5.30** | **150,223,355,904.00 USD** | **-3.88** |
| VZ | 12.19 | 1.87 | 7.49 | 1.50 | 198,111,789,056.00 USD | 26.61 |
| TMUS | 15.03 | 2.94 | 7.88 | 7.40 | 165,098,225,664.00 USD | -17.32 |
| BCE | 11.28 | 1.31 | 7.30 | 2.20 | 19,461,814,272.00 USD | -4.72 |

Peers fetched as_of: 2026-12-15; T reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikwFBVV95cUxPTjhzR09pYjZjX05uWnYxQThtSFEwZWxIRlhNSkdwcUpPaWU5SWpMcW5KQmlRamtIaThqTmthM253NkZoQVBWUjNWOUh2ZzNwcHd2UEhyNzVwT1JneDBkR1dnSHYycnBYMXFFSy1NRXhVbnZtZGJtbVo0b3BtRktLWmEtTWxUbWhzbTFCeUYyWjlMTDQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPTXNuSm1rSkVXSjFObWc0Sy05ZDMwVHdLbFF3d1BzcHNCZVM4YU8ySm9jT01jdXRqdUVTNE9Sc3p1ZFRnWGVFNXBOVnhnQjZfWnB6Tk5weGEzb0ZhdktlaWdFWGZBek81ZGlXS2NvQ2Jud19BRHVnaDg3aEFkaVRGM0Rqb0VjdGR4aUpxMnNOWUNzbkRVR2JVZXBlWnBBWTJ6N3lvbQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDdFZWdEMVZMVDFSeWRjUVlsZEJMSnNVOEhOaUROT1R0X1M1c05iMXFiZ0lpaEVfN1NtaXBKSjZqcVRSc0lNd19TcjN2WjA1YlFaTkQtc3VaN1BUekVwbUlaU3BrUFlYQndmMVhBUUE4Y21BMXI2R1BYQmdpWFF5UWFiTEhYbnNTY2pGeXU0Tzh6TlRpSDF2eElOQVA?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPZE9MQXFfMUJnT1NPYW52V01NRUF4dUxGY1k3WHNWa1FDMVdXZ3pEcUpSMzNEeXJ1MmVTMnMwNi1COG9KQ2JjY1FCUEZQaFdCOXFPeTBfT3BIRkREakhhRVM3SzVyeGVsRzBfZmhrNGN2ck5kTGQtZEVrT1BJQlUyQzE0NWtSQkZzaUp4TTdwSEx2ZW5IN1R3M0gwUzVoSU5lX3A4LUZVTWhnZE1yMldjYTRpTWtFQ2hhcEVwLXJ3?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOMlE2VVlEbnJTZkt2bllEQkRfNnJ6MjctYmhObEI3SWVXb3g0dWJSVlJDMDZodDJPYXl4cHdPbEtqWkNxS3hkSVFSeHJ6ckZDcEh0N1BWUnN2d3FXeXVRTzZKbTRXSUxwRGg3WnY5SGk5RWJEaUx0NWlrMndQNWdPVzdLcENFQzA2NlVwSlItaHlvQTd0N2hrZ0ZLaGVCblFONEp0eFZUb0V1Nmg1WFE?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPQjVHOW1hYnZtQ2hwMWFOTktPRnE1bm56QWxqSzJtbUhJbWVNczh5bFg3dFg3ZEhDMmZBNHRJY0x4U081cXdhcWZQbGk0WTRkR1RaUVoxOENoSHkyUUVhZVltaUN1c0xYM0dZaG8zX1lVNDlXRUJxSDBHeUQ0Ymk5amtZdktsS3ZyQ1gwRHlhVQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOUVZoLUEtcEtIYVNnamlnN2F3dWRNVTNsUnNlSXB0czRZa2VqUFBuQzYtVF91aTRhVHhia0dFZDhvYmJ1WEFYUmtiMktZMjVHZjNEV1d3bEJ5NXI5b0h2ZE1mZmlYTzdsSWpvaUR4RTJHM3dJTXdnWGluMWRzZ3ZfZmZZUjVkN0s4Q2RJcUxTYmVjRFpq?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxPT0pVMkl2dUVsOUV3R1lvOXNhZktpWVd0RXVUcVF6a0xTRDZVTUtoQnFJdFlsNVpNOUh2MXZZVlNpRGRTeFNFWG5TQjd0X2tYQl9JcUdkMTFfaFNpWTFpS0NOMVpoY25ackRjWGU1aHFKOFJuTE1pN0xHOTRNNVR5bjBWM1JWUjRZeVZTZjJCOGJqZ21PSTRrT3o2d1ZzUXZ1VHRJVVUzZUZDUXM4YUtlS3pZd3RKUVBPcHBVcUc3VWNhRVBKLVMtcw?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPNFJtcGg5b2lNQnR5UDNTTFE0dU1ac2R6MkMxUkkxdmFueTJrQ0UtNmViU2lnd2xRc3BZUTFpSUlQNk1mOXdnVWRiWkRtaGdsalZ3NFVmMWc0MW1sYVpfMGhYd3piVjU5dDBwc3hXUElZN2l2TFZKcWotdmVjdlE5QXJleHhWb0xObV9TaUc0VmUyMEZoN1Z4QWZtN2FJY2w1?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOVWltOW4zSkdrSzdWR0RSWXhKaW0zSGZsZ0dQNmZwbGdNbUtodU1BcXhtdlUydzVRbTJFeGtUaThyRzY3NjVPbWlPaFU5dUh3VGpRb1JsbDJTUm5fWVpEUUVVV0pUdG14THlpQ2swT29HdTNkZFR4Z3NXNVZFM1lvNlFHZ1E4WmllUXQzUlcxZWJaaHBOQlYxTkREQ1Y5dk04?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9kQ3Z4R1F3ZHJrWFp0VHoxM01mRkQ1RmE4czU0UmhvaDBMdkhMcVhzYnBWNVlzZjZUYTFCTDRmU1VTT2hGVDhDT2thak1GZ3JvZGxpSjZRVXNGVnZQZVlTQ1FiOFRvQjd3RUZUY2ZFbHFhcllZeTE3Yk5RcXpyUXc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOVVZPTmVGQ0JXRUNrQnIwZWVOVjBtNWI4U0VabjVIZDhHaEZIeHpPLXV1UWdrX21vSTFzVG15bGRPWHZrU0p5Sy1wWHBYMUoyUmt4cnpfSS1VU1pqTERvVmt0ZS16WkJMZmFUa3JFbHU1X3F2Q2pIbFRqOXZ6Wkhfb3BzenFMM0tvTkFrUjlkcmlqRVcxT043aFFBMTdud1BjM05LSmFndWMweFJxeHVWSXhxZ2VDdF9yc0xXTXZDamc0Mkl2eVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
