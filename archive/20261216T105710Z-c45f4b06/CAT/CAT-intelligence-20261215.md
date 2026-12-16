# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T10:59:49.076847+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 8, 'ai': 5, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 10 named publishers; 0 exact duplicates; 17 HTTPS source links; largest publisher share 35.29%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 532.2000 |
| Return 1D (%) | 0.4151 |
| Return 1W (%) | -5.5864 |
| Return 1M (%) | -11.3296 |
| Return YTD (%) | -6.3093 |
| Return 1Y (%) | -10.2300 |
| Annualized volatility (%) | 43.4838 |
| Beta vs SPY | 1.8150 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | -0.0013 |
| Downside deviation (rf=0, %) | 31.2215 |
| Sortino (rf=0) | -0.0018 |
| Historical VaR 95% (1D, %) | 4.6101 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6442 |
| Tracking error vs SPY (%) | 35.5575 |
| P/E (trailing) | 20.89 |
| P/B | 11.26 |
| EV/EBITDA | 16.52 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 16.44 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.64 |
| MA50 | 639.0315 |
| Close vs MA50 (%) | -16.7177 |
| MA200 | 786.8328 |
| Close vs MA200 (%) | -32.3617 |
| RSI (14, Wilder) | 36.6333 |
| MACD (12,26) | -23.2593 |
| MACD signal (9) | -25.0744 |
| MACD histogram | 1.8151 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 532.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4151 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.5864 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.3296 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.3093 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -10.2300 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.4838 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.2215 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0018 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.6101 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6442 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.5575 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8150 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0013 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.4436 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.6429 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.8893 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.6333 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8151 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.7177 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -32.3617 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Summary: Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5>

### CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Summary: CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5>

### Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Summary: Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5>

### Caterpillar stock slides after data center developer halted construction on financing woes
- Summary: Caterpillar stock slides after data center developer halted construction on financing woes
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5OczI5cjNXSU52Sk9DZDlmelRiVjdYazhaSVIweUk3NVhyX3o0TkNhTndtSl9hakVhOHBhME5lZC12UXlsekRBdWNZNkVLY3o2SFhnUGNzRXNJa1owZG82WV90YXJ3MllrY2FPVWE4aG1pWHJVcHBHNFpUa2NocnM?oc=5>

### Caterpillar Stock Plunges 8% as an AI Data Center Hits Pause
- Summary: Caterpillar shares fell 8% after an AI data center project was paused, signaling operational uncertainty.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.85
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

### Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Summary: Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5>

### Caterpillar Inc. Maintains Dividend
- Summary: Caterpillar Inc. Maintains Dividend
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxONzlEcXFXQkV4S0NUcGp2ZXBZaHlmZnNMUnNKcHl2X0pKNXJrdnhiZFlnRjdYSUE5aUljNG9aa19lU3VYRUFfX1hkTl9vZmxvQ3Y4bHA5Z1NPd2JWLVpFZnktSDJTSE8zVHlEOFN5THNaWnRzMTBpbktvNG05M0dac0Q5dw?oc=5>

### Caterpillar: Healthy Backlog, Strong Earnings Growth And A Compelling Valuation (NYSE:CAT)
- Summary: Highlights strong backlog and earnings growth, indicating positive outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5>

## RISKS

### JPMorgan Just Slashed Its Price Target on Caterpillar Stock as AI Spending Fears Swirl. Why Investors Should Ignore the Noise.
- Summary: JPMorgan lowered its price target for Caterpillar amid AI spending concerns.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5>

### Caterpillar (CAT) Backlog Takes A Hit After 2 Gigawatt AI Project Pause
- Summary: Backlog decline as a 2 GW AI project pauses, signaling potential revenue impact for Caterpillar.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPeFpEb3kyN2llNzhrempqSHJIdlh5WUVGRHhWalN5Y3lEM0N3TWhyaUZxNm5UQ3FFTVZOSUk0eUFRbDc0UG1TZkxOakx4Y2JjUUhGaUN4RUVVUmJSWEhnVDMtVnRjTFJTb0RtN0VRVWd5dXMzVkVKY09ZaVFUZVFsbE4xWnVCNGFEcmtMYkN6bU9YNGJhZkp5VGJBRHZzeU0?oc=5>

### CAT Stock In Focus: Wells Fargo Flags Monarch Project Financing Risks, Barclays Sees Potential Backlog Impact
- Summary: Wells Fargo highlights financing risks for Monarch project; Barclays notes potential backlog impact on Caterpillar’s operations.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNMkNpX3dfUFpXMzllUDRtZGk4QnFiWDhUTks2Rkpvbk5pTUJqNUFlUlg1NFBYc1VialNDbGlneFFaSHZvd2tFa0FHUDgtVW95SU1QZGZCVktoeXVoMW5VZlduQXR2REFoQ1ZRZkMyTk5nMFp6TlhFTU5wb20xcnU4SHRVeTBmMVFXVVdKNGRMN3FkdkRBalNJ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **20.89** | **11.26** | **16.52** | **17.30** | **241,838,522,368.00 USD** | **-10.23** |
| DE | 34.54 | 5.84 | 24.66 | -1.80 | 165,040,406,528.00 USD | 30.62 |
| CNH | 54.67 | 1.82 | 35.51 | -1.00 | 18,435,117,056.00 USD | 18.20 |
| CMI | 17.68 | 4.36 | 11.76 | 13.50 | 58,037,309,440.00 USD | -15.63 |

Peers fetched as_of: 2026-12-15; CAT reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5OczI5cjNXSU52Sk9DZDlmelRiVjdYazhaSVIweUk3NVhyX3o0TkNhTndtSl9hakVhOHBhME5lZC12UXlsekRBdWNZNkVLY3o2SFhnUGNzRXNJa1owZG82WV90YXJ3MllrY2FPVWE4aG1pWHJVcHBHNFpUa2NocnM?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPU2twaWphWElCX2ItWVk3U09memRSanFIU0ZKRS1CSHdpaVNXUXlvckp4N284RV9DYnh6UWNzZ3JKTUY3TVdRUVZZVW9wYlNxOWtEOU5uN0FrQXBzY3R0Qi10and2b3pHdWw1bHV0LUx1enQzSzZFUkN2Z3FZbXJsNU5lNlFiZw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxONzlEcXFXQkV4S0NUcGp2ZXBZaHlmZnNMUnNKcHl2X0pKNXJrdnhiZFlnRjdYSUE5aUljNG9aa19lU3VYRUFfX1hkTl9vZmxvQ3Y4bHA5Z1NPd2JWLVpFZnktSDJTSE8zVHlEOFN5THNaWnRzMTBpbktvNG05M0dac0Q5dw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPeFpEb3kyN2llNzhrempqSHJIdlh5WUVGRHhWalN5Y3lEM0N3TWhyaUZxNm5UQ3FFTVZOSUk0eUFRbDc0UG1TZkxOakx4Y2JjUUhGaUN4RUVVUmJSWEhnVDMtVnRjTFJTb0RtN0VRVWd5dXMzVkVKY09ZaVFUZVFsbE4xWnVCNGFEcmtMYkN6bU9YNGJhZkp5VGJBRHZzeU0?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNMkNpX3dfUFpXMzllUDRtZGk4QnFiWDhUTks2Rkpvbk5pTUJqNUFlUlg1NFBYc1VialNDbGlneFFaSHZvd2tFa0FHUDgtVW95SU1QZGZCVktoeXVoMW5VZlduQXR2REFoQ1ZRZkMyTk5nMFp6TlhFTU5wb20xcnU4SHRVeTBmMVFXVVdKNGRMN3FkdkRBalNJ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
