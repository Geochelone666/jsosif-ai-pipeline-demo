# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:14:59.203573+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 5, 'ai': 9, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 6 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 56.25%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 351.1900 |
| Return 1D (%) | -0.7938 |
| Return 1W (%) | -0.8134 |
| Return 1M (%) | 1.9809 |
| Return YTD (%) | 29.6305 |
| Return 1Y (%) | 24.4837 |
| Annualized volatility (%) | 24.9709 |
| Beta vs SPY | 0.5653 |
| Max drawdown (%) | -13.7985 |
| Sharpe (rf=0) | 1.0057 |
| Downside deviation (rf=0, %) | 17.0494 |
| Sortino (rf=0) | 1.4729 |
| Historical VaR 95% (1D, %) | 2.0034 |
| Historical ES 95% (1D, %) | 3.4742 |
| Correlation vs SPY | 0.3400 |
| Tracking error vs SPY (%) | 24.3739 |
| P/E (trailing) | 39.49 |
| P/B | 45.61 |
| EV/EBITDA | 29.98 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 33.28 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.07 |
| MA50 | 343.8859 |
| Close vs MA50 (%) | 2.1240 |
| MA200 | 305.3228 |
| Close vs MA200 (%) | 15.0225 |
| RSI (14, Wilder) | 52.4228 |
| MACD (12,26) | 3.0235 |
| MACD signal (9) | 3.1970 |
| MACD histogram | -0.1734 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 351.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7938 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.8134 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.9809 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.6305 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.4837 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 24.9709 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.0494 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4729 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.4742 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3400 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3739 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5653 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.7985 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0057 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.2764 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0666 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 39.4862 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4228 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1734 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.1240 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.0225 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Apple Stock Has Run Too Far
- Summary: Apple shares appear overvalued, raising concerns about a potential correction.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPLWg2c0dlU29XLWRXa0tDNUd4MzFGNE55ZXp3cUptSk5mbTBlel9LZDFhcnNwSkpXX1NwWXVJRnFaSWN2Q011cDVjSnkySDlrUG5xc2hKaFlrOXhJSFdLTVZzOGdNZ2dVTXJYT2V1dDFQR2R0TFltSW5tRnhyX2pEVDZHdGkxek5vLUZCOGtHX2hzdw?oc=5>

### Apple: Margin Pressure And High Memory Costs Are Temporary (NASDAQ:AAPL)
- Summary: Apple faces temporary margin pressure due to high memory costs.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnZueTNJWDB4RjZkdFpEYVNHTjMxcXc1VWQ2SjdFMk54bWtPLW02bU0tUHVyMlFSNk9WVlhNdG0wb3J1eXBUdXVDajUtTHpETEJxOTJDT25PVFlNTm9nOWNzal96ZWRkLUl3MkZ1THAydkZuLURrWExhT0hxV29Nci1CbVhZUXRvaTljaTRRQmRha2ZTYlBhM0luRUIwc28?oc=5>

### Apple (NASDAQ:AAPL) Stock Edges Lower Pre-Market Today: What Is Behind the Escalating OpenAI Legal Dispute?
- Summary: Apple's stock dips amid escalating OpenAI legal dispute.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOWVRBc1BWQUxleVpVVld2ZXFfREVIakNMbFNFY0Q0WmY5bTU2MGlZXzBNenpBMGRrNHNla0I2cGlQWEVXNldUNmd0dkRncmVDWS1ramFGaWZYcnprOWRJQkNBOFBaWWI2YWQtM0hiQVBqQm53U0ViOVJuemVhZEdnWk9OcWc2dlF4U21mRWpXbGdBdTAxZ2k4eWNlYU5WX1dhVWl4SWxlWV9XMklCQW1udWV0UWJQcDVDSVBwa3RLTVJOSGlNTThveDhmVlNmMTJXX1piVEU3YmQ?oc=5>

## CATALYSTS

### Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Summary: Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5>

### Apple Inc. $AAPL Stock: CenterBook Partners LP Reduces Position
- Summary: Apple Inc. $AAPL Stock: CenterBook Partners LP Reduces Position
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPaVlVWDdKbVNFTll5RWJZR1ZTMVlVOFFjWUZMTENPUXVGcldwTVNyc3JpeENEaVJybWw2ZFV3Ykt2cW5jUFdSU1NqTU1aQTN3NExaMWtlNFNrY1FrYU1zQXVMZzlUUlVQYk9vOW1GeEVoLWo0dmNWc0lXOTV2NnFoNHhBR1dEeEN1clJudTJwN056c1h6Um9nRnpfY2xIejJMRkdZTXVtV0NjOUpQNEczaEtSMVJqTVVSM25mTVVB?oc=5>

### Apple Inc. $AAPL Stock Sold by Liberty Capital Management Inc.
- Summary: Apple Inc. $AAPL Stock Sold by Liberty Capital Management Inc.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQa0xLVGRaVHdtYV93dGNZdEJuUlR0cWx5SUJSZFBCSnpPUEFvSWNjLTQzNldaaGFJUTI2c01Vdmp2THh4c0c0cHhjbElfekRKZldDTVYyemtod3VYT2tuekJiWm5heGVTblU4ZEhpMjVxQkRuRkM3UmZDNFZ6MGxNV2d4TTVTVjYyUHFLT09UemdJQ2hsSHhVVjAzMEE1V1cyZzBiQUxFYS1EbVlKajdGOFR4ZHZubW11YTBOdw?oc=5>

### Apple Inc. $AAPL Stock Purchased by Ashton Thomas Private Wealth LLC
- Summary: Apple Inc. $AAPL Stock Purchased by Ashton Thomas Private Wealth LLC
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNOEx4SmtlWnJQVWNrT2tRel9hdnNVN3R3NVdBaE40YnFuTjFDNDl4cjF3eG5DUUIyUm1yU0NTcmtZbUgzOU1hamxzdGpOcW5KeVlJV294dTNib3NhNzhONU9OZ3BKMXR1dDVEMjdUVzFjOVc1cmpjUmZ5TmgxVktxNGZZR3BnUjJnUEp4UEVVbW1mN1kyRXhLOTN4VHpVVW5YR1hTNDVSaGlwU29jV1ZsWFBPcDFpZG5MMU8zTVEtandRaEplMFE?oc=5>

### Apple Inc. $AAPL Stock: Schmidt P J Investment Management Inc. Lowers Holdings
- Summary: Apple Inc. $AAPL Stock: Schmidt P J Investment Management Inc. Lowers Holdings
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMkhGY2NnZVljX2hJYUtTYThoMXlxYmNfYTNUOVM2blZ6SzlIZzdrR1B1cGU0ZENudTFDSFE1TW05bFJPTUxNVkR3VkNSZnhrNl95eW5BdTBmdGVzQk14dzlveUI1X3gtemlrWmdfQXR1Nk12cDd4X3ZwTS10elFaSmtVcmlZZWhZUkNWNTM3V2otQkdxSG0yNDJlUnUtdDA2RDVtbF9yenotVThUZG9fN1ozNTZ0S3JybThWd1pUeDFYZVd0eWZuX3NQdk9GRTRG?oc=5>

### Apple (AAPL) Stock Hits New 52-Week High
- Summary: Apple shares reach a new 52‑week high.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5>

### Apple Inc. $AAPL Stock: Principle Wealth Partners LLC Boosts Position
- Summary: Principle Wealth Partners LLC increased its Apple holdings, signaling confidence in the company.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQWlRNczBidm1YbUV5NkZKWFkzaUhqX3dzZ193NDV0UTFxV1JKR01WVURGMmotMERMM21vYS1CeXNpQWVWcGtaWHFJcmtUU2c5Z3RxUjQzd28ycEdFeW5fckZ6YURHc0RnVXQ3UFdIOVN3SFBta3NxQ2gzMnhmOWd6MkI3UWl0YTBYOGp1SXEtVVFIbGliN0pVa2Jvci04T2JTc3hXaHFwN2t5TDRSMUdOTVFzTWVIQUpsbmMybjRtblRTbFI5dkE?oc=5>

### Apple Inc. $AAPL Stock Position Lifted by Ullmann Wealth Partners Group LLC
- Summary: Ullmann Wealth Partners Group LLC raised its Apple stake, indicating bullish outlook.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxOeU1HTGEzS3VIRW11RmNWNGc0Tkx6QUg4ZS02U21tRkVGRFRMa083eTZSREpEQ2RMZVQ1akE2SFh4Q3hrMUJhR1B3NDRGODZYMVdONmFPMUx5R24zNmhlNF9xTTZyelN1bFZWLVRKUXAwV1NpSUNCb3hVQl81WTAwQk9xQW1PV0N4elNqZWtfZEpsTDBsSmVGd3h3Z0dheUpPY1JzQ09WRDBVZFM4S3R0TzRMYnpvZlFXdHN3LXJvQkM1YWx4Ql9pbVV2MHlCRUU?oc=5>

### Apple Inc. $AAPL Stock: Alta Advisers Ltd Boosts Stake
- Summary: Alta Advisers increases stake in Apple, indicating confidence.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQLVA4YkxkM3B6YnpySVZ2dkdWcmtkSkNEdUYtUjZFRzRGRjhMODNwbmJ3bWYxRUpHZ2U2WnlPRFpRaEo2dEE4MEpxaVRaX3FPTVptampNbFpwZVZTNTMyV3Utb01lSm9nZ0Q0NXhFRFQ5aXBQRmVvUVl2cXg4RnhSaWVYQkJQMWNnUUxySmRTWFp1WUg5NkZsbzRzVENsY1BMeGw5UFdyZl9OZWl6MXpJOWFB?oc=5>

### Apple Inc. $AAPL Stock: Valtinson Bruner Financial Planning LLC Grows Position
- Summary: Valtinson Bruner Financial Planning LLC increased its holdings in Apple, indicating confidence in the company’s prospects.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNZkI1ZllzTDEtZUREbG13VEZsRDBQVTlEWmhxZ2ZzZ21NSEoxME1kdU1SOXloUjhUZF9WNmJHUF9uUG9DZ1ZtZU1NRW9pYlRWemd1eDhIVE1scEpjU2hqM0RqTkF0OEhza0otU1FUUFFZblZvOFhiLVR3d3QxRExfUEFydzRqT2tLZTQ5d3dpQXRBXzhMR0dDbG9SU19PX0JTSGhldTBwS2JfT2RodWxyVVpkSVltZ3kwV1RPcWF2c1lYZVVWMTBJR3NxQnlwRDdBX3c?oc=5>

## RISKS

### Apple alleges OpenAI stole 481 trade secrets in talent raid (AAPL:NASDAQ)
- Summary: Apple accuses OpenAI of stealing trade secrets, raising legal risk.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPeXExeEN5bWZaS2lRVV9KcjBLOWxobDFzMnNpZjBZVjZTd250SGxHUlQwSzRjNHhpLVhiM29FaHowT3JCbFJ3QWpKZmVfRFUwdG9KU2V6X012WHlkdGtjYURhSGdlWUM4Z0hIbkdubDUwaXNjUWdTVmpTZGJ3d3BQblY2LU1ya1N1THlpU1JIODIwNmFjcmhXRlJRdHFXQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **39.49** | **45.61** | **29.98** | **11.70** | **5,112,748,572,672.00 USD** | **24.48** |
| MSFT | 24.89 | 7.53 | 17.50 | 18.80 | 3,541,180,874,752.00 USD | -1.51 |
| GOOGL | 15.16 | 5.45 | 19.36 | 24.70 | 3,593,658,957,824.00 USD | -4.49 |
| SONY | 20.69 | 2.93 | 0.30 | 10.30 | 157,974,806,528.00 USD | -5.77 |

Peers fetched as_of: 2026-12-01; AAPL reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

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

- https://news.google.com/rss/articles/CBMikgFBVV95cUxPLWg2c0dlU29XLWRXa0tDNUd4MzFGNE55ZXp3cUptSk5mbTBlel9LZDFhcnNwSkpXX1NwWXVJRnFaSWN2Q011cDVjSnkySDlrUG5xc2hKaFlrOXhJSFdLTVZzOGdNZ2dVTXJYT2V1dDFQR2R0TFltSW5tRnhyX2pEVDZHdGkxek5vLUZCOGtHX2hzdw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnZueTNJWDB4RjZkdFpEYVNHTjMxcXc1VWQ2SjdFMk54bWtPLW02bU0tUHVyMlFSNk9WVlhNdG0wb3J1eXBUdXVDajUtTHpETEJxOTJDT25PVFlNTm9nOWNzal96ZWRkLUl3MkZ1THAydkZuLURrWExhT0hxV29Nci1CbVhZUXRvaTljaTRRQmRha2ZTYlBhM0luRUIwc28?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOWVRBc1BWQUxleVpVVld2ZXFfREVIakNMbFNFY0Q0WmY5bTU2MGlZXzBNenpBMGRrNHNla0I2cGlQWEVXNldUNmd0dkRncmVDWS1ramFGaWZYcnprOWRJQkNBOFBaWWI2YWQtM0hiQVBqQm53U0ViOVJuemVhZEdnWk9OcWc2dlF4U21mRWpXbGdBdTAxZ2k4eWNlYU5WX1dhVWl4SWxlWV9XMklCQW1udWV0UWJQcDVDSVBwa3RLTVJOSGlNTThveDhmVlNmMTJXX1piVEU3YmQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPaVlVWDdKbVNFTll5RWJZR1ZTMVlVOFFjWUZMTENPUXVGcldwTVNyc3JpeENEaVJybWw2ZFV3Ykt2cW5jUFdSU1NqTU1aQTN3NExaMWtlNFNrY1FrYU1zQXVMZzlUUlVQYk9vOW1GeEVoLWo0dmNWc0lXOTV2NnFoNHhBR1dEeEN1clJudTJwN056c1h6Um9nRnpfY2xIejJMRkdZTXVtV0NjOUpQNEczaEtSMVJqTVVSM25mTVVB?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQa0xLVGRaVHdtYV93dGNZdEJuUlR0cWx5SUJSZFBCSnpPUEFvSWNjLTQzNldaaGFJUTI2c01Vdmp2THh4c0c0cHhjbElfekRKZldDTVYyemtod3VYT2tuekJiWm5heGVTblU4ZEhpMjVxQkRuRkM3UmZDNFZ6MGxNV2d4TTVTVjYyUHFLT09UemdJQ2hsSHhVVjAzMEE1V1cyZzBiQUxFYS1EbVlKajdGOFR4ZHZubW11YTBOdw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNOEx4SmtlWnJQVWNrT2tRel9hdnNVN3R3NVdBaE40YnFuTjFDNDl4cjF3eG5DUUIyUm1yU0NTcmtZbUgzOU1hamxzdGpOcW5KeVlJV294dTNib3NhNzhONU9OZ3BKMXR1dDVEMjdUVzFjOVc1cmpjUmZ5TmgxVktxNGZZR3BnUjJnUEp4UEVVbW1mN1kyRXhLOTN4VHpVVW5YR1hTNDVSaGlwU29jV1ZsWFBPcDFpZG5MMU8zTVEtandRaEplMFE?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMkhGY2NnZVljX2hJYUtTYThoMXlxYmNfYTNUOVM2blZ6SzlIZzdrR1B1cGU0ZENudTFDSFE1TW05bFJPTUxNVkR3VkNSZnhrNl95eW5BdTBmdGVzQk14dzlveUI1X3gtemlrWmdfQXR1Nk12cDd4X3ZwTS10elFaSmtVcmlZZWhZUkNWNTM3V2otQkdxSG0yNDJlUnUtdDA2RDVtbF9yenotVThUZG9fN1ozNTZ0S3JybThWd1pUeDFYZVd0eWZuX3NQdk9GRTRG?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQWlRNczBidm1YbUV5NkZKWFkzaUhqX3dzZ193NDV0UTFxV1JKR01WVURGMmotMERMM21vYS1CeXNpQWVWcGtaWHFJcmtUU2c5Z3RxUjQzd28ycEdFeW5fckZ6YURHc0RnVXQ3UFdIOVN3SFBta3NxQ2gzMnhmOWd6MkI3UWl0YTBYOGp1SXEtVVFIbGliN0pVa2Jvci04T2JTc3hXaHFwN2t5TDRSMUdOTVFzTWVIQUpsbmMybjRtblRTbFI5dkE?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxOeU1HTGEzS3VIRW11RmNWNGc0Tkx6QUg4ZS02U21tRkVGRFRMa083eTZSREpEQ2RMZVQ1akE2SFh4Q3hrMUJhR1B3NDRGODZYMVdONmFPMUx5R24zNmhlNF9xTTZyelN1bFZWLVRKUXAwV1NpSUNCb3hVQl81WTAwQk9xQW1PV0N4elNqZWtfZEpsTDBsSmVGd3h3Z0dheUpPY1JzQ09WRDBVZFM4S3R0TzRMYnpvZlFXdHN3LXJvQkM1YWx4Ql9pbVV2MHlCRUU?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQLVA4YkxkM3B6YnpySVZ2dkdWcmtkSkNEdUYtUjZFRzRGRjhMODNwbmJ3bWYxRUpHZ2U2WnlPRFpRaEo2dEE4MEpxaVRaX3FPTVptampNbFpwZVZTNTMyV3Utb01lSm9nZ0Q0NXhFRFQ5aXBQRmVvUVl2cXg4RnhSaWVYQkJQMWNnUUxySmRTWFp1WUg5NkZsbzRzVENsY1BMeGw5UFdyZl9OZWl6MXpJOWFB?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNZkI1ZllzTDEtZUREbG13VEZsRDBQVTlEWmhxZ2ZzZ21NSEoxME1kdU1SOXloUjhUZF9WNmJHUF9uUG9DZ1ZtZU1NRW9pYlRWemd1eDhIVE1scEpjU2hqM0RqTkF0OEhza0otU1FUUFFZblZvOFhiLVR3d3QxRExfUEFydzRqT2tLZTQ5d3dpQXRBXzhMR0dDbG9SU19PX0JTSGhldTBwS2JfT2RodWxyVVpkSVltZ3kwV1RPcWF2c1lYZVVWMTBJR3NxQnlwRDdBX3c?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPeXExeEN5bWZaS2lRVV9KcjBLOWxobDFzMnNpZjBZVjZTd250SGxHUlQwSzRjNHhpLVhiM29FaHowT3JCbFJ3QWpKZmVfRFUwdG9KU2V6X012WHlkdGtjYURhSGdlWUM4Z0hIbkdubDUwaXNjUWdTVmpTZGJ3d3BQblY2LU1ya1N1THlpU1JIODIwNmFjcmhXRlJRdHFXQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
