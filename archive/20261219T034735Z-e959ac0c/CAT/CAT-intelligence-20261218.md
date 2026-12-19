# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:55:28.845074+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 6, 'ai': 7, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 27.78%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 571.1100 |
| Return 1D (%) | 0.2581 |
| Return 1W (%) | 7.7566 |
| Return 1M (%) | 2.2084 |
| Return YTD (%) | 0.5405 |
| Return 1Y (%) | 1.7914 |
| Annualized volatility (%) | 43.4995 |
| Beta vs SPY | 1.7699 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2581 |
| Downside deviation (rf=0, %) | 30.8253 |
| Sortino (rf=0) | 0.3642 |
| Historical VaR 95% (1D, %) | 4.4448 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6448 |
| Tracking error vs SPY (%) | 35.4176 |
| P/E (trailing) | 22.41 |
| P/B | 12.16 |
| EV/EBITDA | 17.67 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 17.77 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.52 |
| MA50 | 617.0349 |
| Close vs MA50 (%) | -7.4428 |
| MA200 | 783.4285 |
| Close vs MA200 (%) | -27.1012 |
| RSI (14, Wilder) | 48.9438 |
| MACD (12,26) | -16.6282 |
| MACD signal (9) | -22.0345 |
| MACD histogram | 5.4062 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 571.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2581 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.7566 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.2084 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.5405 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.7914 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.4995 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8253 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3642 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4448 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6448 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4176 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7699 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2581 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.7693 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5204 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.4140 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.9438 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 5.4062 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.4428 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -27.1012 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Summary: Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5>

### Caterpillar upgraded by Barclays with a new price target
- Summary: Caterpillar upgraded by Barclays with a new price target
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5>

### Caterpillar (CAT) Stock Still Looks Cheap Following Its 190% Run
- Summary: Stock appears undervalued after a strong run, suggesting potential upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5>

### Why Is Caterpillar (CAT) Stock Up Today? Barclays Upgrade to Overweight
- Summary: Barclays raises Caterpillar to overweight, boosting investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5>

## HEADWINDS

### Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Summary: Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5>

### CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Summary: CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5>

### Is CAT Stock’s Drop A Bargain Or A Warning?
- Summary: Recent price decline raises concerns about potential downside risk.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5>

### Caterpillar Stock Plunges 8% as an AI Data Center Hits Pause
- Summary: Caterpillar shares fell 8% after an AI data center project was paused, signaling potential operational concerns.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5>

## CATALYSTS

### Caterpillar (CAT) Stock Sees Modest Fair Value Cut As Analyst Views Split
- Summary: Caterpillar (CAT) Stock Sees Modest Fair Value Cut As Analyst Views Split
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5>

### Caterpillar Maintains $1.63 Quarterly Dividend
- Summary: Caterpillar Maintains $1.63 Quarterly Dividend
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPU2twaWphWElCX2ItWVk3U09memRSanFIU0ZKRS1CSHdpaVNXUXlvckp4N284RV9DYnh6UWNzZ3JKTUY3TVdRUVZZVW9wYlNxOWtEOU5uN0FrQXBzY3R0Qi10and2b3pHdWw1bHV0LUx1enQzSzZFUkN2Z3FZbXJsNU5lNlFiZw?oc=5>

### Caterpillar's 35% Drop Over 3 Months: Why One Wall Street Pro Predicts 67% Gains From Here
- Summary: Analyst forecasts significant upside after recent decline.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPMk5HNlJ2dElYRVlyNlhvVGVmb1A5TXFUUVdBaUtQMUs0ZThxU3phcXZiNnRCQjkxZ25zRzAzcGpZVHZjNXNwdVJFYWtYWG44Vy1ONGZTSEExWkEzQlM2OFN2TW1IcUE0aHQxT05HU0JIMFVTazJOcDJKQm5rbFI3WU5lMWpURWNkX0hKMVdHTExQRnlxT2xtOVdPb2haYmlZbUp1RnBCa0E2NXpLWmE2ckdIVkFzakY0OGJKcEFELWxubjFESmRBb1Z3?oc=5>

### Barclays upgrades Caterpillar stock rating, cuts price target to $625 By Investing.com
- Summary: Rating upgrade with lower target reflects mixed outlook.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOczNRX1VLYk5xOTlRbExzUjRuZTNrc1dNR0xhME8zd3paaF9BekhLcGU3eFY2SW9XQ2dpLWhTS0hEcEh0VFZUSU9WSUpCajB1WVdtWFdhWFlkUVdfRHdncmN6SWhkMXRfanFTSEZ6RUc3NEs3LWZlRENsRktPbXJxQkdRZHNPeUdla3JqTUxESjAwcHAzd0t5dko3Ri1zN0lNeFhwN3FBWmhBaUx0RlQ3bWV6TkFJS3BQSEhMdG44QzdCWGlPSURF?oc=5>

## RISKS

### JPMorgan Just Slashed Its Price Target on Caterpillar Stock as AI Spending Fears Swirl. Why Investors Should Ignore the Noise.
- Summary: JPMorgan lowered its price target for Caterpillar amid AI spending concerns.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **22.41** | **12.16** | **17.67** | **17.30** | **261,336,596,480.00 USD** | **1.79** |
| DE | 34.69 | 5.94 | 24.98 | -1.80 | 167,897,595,904.00 USD | 32.58 |
| CNH | 54.86 | 1.83 | 35.56 | -1.00 | 18,499,352,576.00 USD | 20.53 |
| CMI | 18.16 | 4.45 | 12.00 | 13.50 | 59,353,878,528.00 USD | -12.11 |

Peers fetched as_of: 2026-12-18; CAT reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPU2twaWphWElCX2ItWVk3U09memRSanFIU0ZKRS1CSHdpaVNXUXlvckp4N284RV9DYnh6UWNzZ3JKTUY3TVdRUVZZVW9wYlNxOWtEOU5uN0FrQXBzY3R0Qi10and2b3pHdWw1bHV0LUx1enQzSzZFUkN2Z3FZbXJsNU5lNlFiZw?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPMk5HNlJ2dElYRVlyNlhvVGVmb1A5TXFUUVdBaUtQMUs0ZThxU3phcXZiNnRCQjkxZ25zRzAzcGpZVHZjNXNwdVJFYWtYWG44Vy1ONGZTSEExWkEzQlM2OFN2TW1IcUE0aHQxT05HU0JIMFVTazJOcDJKQm5rbFI3WU5lMWpURWNkX0hKMVdHTExQRnlxT2xtOVdPb2haYmlZbUp1RnBCa0E2NXpLWmE2ckdIVkFzakY0OGJKcEFELWxubjFESmRBb1Z3?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOczNRX1VLYk5xOTlRbExzUjRuZTNrc1dNR0xhME8zd3paaF9BekhLcGU3eFY2SW9XQ2dpLWhTS0hEcEh0VFZUSU9WSUpCajB1WVdtWFdhWFlkUVdfRHdncmN6SWhkMXRfanFTSEZ6RUc3NEs3LWZlRENsRktPbXJxQkdRZHNPeUdla3JqTUxESjAwcHAzd0t5dko3Ri1zN0lNeFhwN3FBWmhBaUx0RlQ3bWV6TkFJS3BQSEhMdG44QzdCWGlPSURF?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOdm5jcmduNG1WRUktTU1wU2s2RXNMNmhUZjNHQjRnVHZrYkp1YXFYZHZBbElBSy00aWpHc0hZc0VYUVp2c1VpMmtHSDJOa1F6aW1iN3pmd2tlekoyeDBtaE5HT0VzQzlLcXZxdm91b1d2U05vNHhwSTJMLXVqcW1XRWh0TVlCaDIzOENVSWtwRlhwOTdBMm5LN1dpei14TkF1OV9FTWxUZTVKdkJvT1g5UTMzUHBLNWVQOXVKSnZxOVhMejF4ZTNF?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
