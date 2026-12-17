# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:55:59.499762+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 12, 'ai': 3, 'unknown': 6, 'irrelevant': 3})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 544.6300 |
| Return 1D (%) | 3.0520 |
| Return 1W (%) | -5.2603 |
| Return 1M (%) | -4.5329 |
| Return YTD (%) | -4.1211 |
| Return 1Y (%) | -6.7357 |
| Annualized volatility (%) | 43.5099 |
| Beta vs SPY | 1.8115 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.0563 |
| Downside deviation (rf=0, %) | 31.1667 |
| Sortino (rf=0) | 0.0786 |
| Historical VaR 95% (1D, %) | 4.6084 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6450 |
| Tracking error vs SPY (%) | 35.5458 |
| P/E (trailing) | 20.88 |
| P/B | 11.60 |
| EV/EBITDA | 16.95 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 16.95 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.59 |
| MA50 | 626.3437 |
| Close vs MA50 (%) | -13.0461 |
| MA200 | 784.8710 |
| Close vs MA200 (%) | -30.6090 |
| RSI (14, Wilder) | 41.3115 |
| MACD (12,26) | -22.6061 |
| MACD signal (9) | -24.3714 |
| MACD histogram | 1.7654 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 544.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.0520 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.2603 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.5329 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.1211 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.7357 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5099 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.1667 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0786 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.6084 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6450 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.5458 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8115 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0563 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.9454 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5943 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.8831 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.3115 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.7654 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -13.0461 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -30.6090 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar upgraded at Barclays as mining recovery broadens growth prospects beyond AI (CAT)
- Summary: Caterpillar upgraded at Barclays as mining recovery broadens growth prospects beyond AI (CAT)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwJBVV95cUxPQk0xRUF2ejNlajM5anVUbHpBVGNrb1B2SmJyVlBVSTRSTnJXRWtsckN4dUxlVFVNOGFQeU1Lb1UwNnFFWlp6ZmItSllTZFFUMHFaMGVtRFZJeEJTWnR3eGNyN0dQOF9xOGpxYlFhd2RMZkNGRVZNdlRZMmU1cjg2b2xycThna2xJX0NHVWpHMVNEdHB1TE5JZXhyTDQ4ZjNDR2VGYnFydDU4a3h1bnhsYzdtMk9WVVJIX2tkV2c3YjZYT01uTTFpSkpvaWxUQ00weVltalhfcng2c2lFWHJVNEZyMHRjb2RaRnlMb0dSNUpnUG9VOTB0T21Iai05RkZ3eDJUM3h4dWpnLVFVb2R2bEhTRzBwZ3c?oc=5>

### Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Summary: Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5>

### Caterpillar upgraded by Barclays with a new price target
- Summary: Caterpillar upgraded by Barclays with a new price target
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5>

### Caterpillar Inc Stock (CAT) Moved Up by 3.51% on Dec 16: What Investors Need To Know
- Summary: Caterpillar Inc Stock (CAT) Moved Up by 3.51% on Dec 16: What Investors Need To Know
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPaVdmS082NEFQWjRpTFZwUnB1Z0x6TmFxMWFKV19VNWpfbUlCVlFKSGtZVnpoTk1jSmVJWjF3emdQVVFyTHdsZVYyRVBPbkZnMVAtRnlJeFVRTHhUbUxCV1Z3U1p1ZGd2UHJVSnd0dHNlUHc4QTkwSktheGFFN2lvY2lUM2pkdmlSMlE?oc=5>

## HEADWINDS

### Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Summary: Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5>

### Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Summary: Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5>

### CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Summary: CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5>

### Caterpillar (CAT) Stock Is Down 6.5% Today: Data Center Backlog Questions
- Summary: Caterpillar (CAT) Stock Is Down 6.5% Today: Data Center Backlog Questions
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNRnFPQlYzaTVUaHlaUVBKNVNTd3hTYnFhNmQyNW1zcUZuTG1qckswMjAxYWR4NHFvS0cyenBRekJEUG40ZFRCY3ZKTlJwQzBKbk9GTlRqSXdtUUY3cFpCeTB4dHQ4R1h0RkNzUE5WYmk5SzAyTlowS2hndkV4elU5OEdWV3pacDNjODg3bFNKc1dENkh5TmVlLTB3RnNneTFlanNDc1ZSdkc1Y2s?oc=5>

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

### Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Summary: Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5>

### Caterpillar Maintains $1.63 Quarterly Dividend
- Summary: Caterpillar Maintains $1.63 Quarterly Dividend
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPU2twaWphWElCX2ItWVk3U09memRSanFIU0ZKRS1CSHdpaVNXUXlvckp4N284RV9DYnh6UWNzZ3JKTUY3TVdRUVZZVW9wYlNxOWtEOU5uN0FrQXBzY3R0Qi10and2b3pHdWw1bHV0LUx1enQzSzZFUkN2Z3FZbXJsNU5lNlFiZw?oc=5>

## RISKS

### JPMorgan Just Slashed Its Price Target on Caterpillar Stock as AI Spending Fears Swirl. Why Investors Should Ignore the Noise.
- Summary: JPMorgan lowered its price target for Caterpillar amid AI spending concerns.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5>

### CAT Stock In Focus: Wells Fargo Flags Monarch Project Financing Risks, Barclays Sees Potential Backlog Impact
- Summary: Wells Fargo highlights financing risks for Monarch project; Barclays notes potential backlog impact on Caterpillar’s operations.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNMkNpX3dfUFpXMzllUDRtZGk4QnFiWDhUTks2Rkpvbk5pTUJqNUFlUlg1NFBYc1VialNDbGlneFFaSHZvd2tFa0FHUDgtVW95SU1QZGZCVktoeXVoMW5VZlduQXR2REFoQ1ZRZkMyTk5nMFp6TlhFTU5wb20xcnU4SHRVeTBmMVFXVVdKNGRMN3FkdkRBalNJ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **20.88** | **11.60** | **16.95** | **17.30** | **249,219,514,368.00 USD** | **-6.74** |
| DE | 33.65 | 5.76 | 24.42 | -1.80 | 162,856,452,096.00 USD | 25.85 |
| CNH | 53.71 | 1.79 | 35.29 | -1.00 | 18,113,947,648.00 USD | 18.26 |
| CMI | 17.67 | 4.36 | 11.77 | 13.50 | 58,090,737,664.00 USD | -16.31 |

Peers fetched as_of: 2026-12-16; CAT reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMilwJBVV95cUxPQk0xRUF2ejNlajM5anVUbHpBVGNrb1B2SmJyVlBVSTRSTnJXRWtsckN4dUxlVFVNOGFQeU1Lb1UwNnFFWlp6ZmItSllTZFFUMHFaMGVtRFZJeEJTWnR3eGNyN0dQOF9xOGpxYlFhd2RMZkNGRVZNdlRZMmU1cjg2b2xycThna2xJX0NHVWpHMVNEdHB1TE5JZXhyTDQ4ZjNDR2VGYnFydDU4a3h1bnhsYzdtMk9WVVJIX2tkV2c3YjZYT01uTTFpSkpvaWxUQ00weVltalhfcng2c2lFWHJVNEZyMHRjb2RaRnlMb0dSNUpnUG9VOTB0T21Iai05RkZ3eDJUM3h4dWpnLVFVb2R2bEhTRzBwZ3c?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPaVdmS082NEFQWjRpTFZwUnB1Z0x6TmFxMWFKV19VNWpfbUlCVlFKSGtZVnpoTk1jSmVJWjF3emdQVVFyTHdsZVYyRVBPbkZnMVAtRnlJeFVRTHhUbUxCV1Z3U1p1ZGd2UHJVSnd0dHNlUHc4QTkwSktheGFFN2lvY2lUM2pkdmlSMlE?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNRnFPQlYzaTVUaHlaUVBKNVNTd3hTYnFhNmQyNW1zcUZuTG1qckswMjAxYWR4NHFvS0cyenBRekJEUG40ZFRCY3ZKTlJwQzBKbk9GTlRqSXdtUUY3cFpCeTB4dHQ4R1h0RkNzUE5WYmk5SzAyTlowS2hndkV4elU5OEdWV3pacDNjODg3bFNKc1dENkh5TmVlLTB3RnNneTFlanNDc1ZSdkc1Y2s?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5OczI5cjNXSU52Sk9DZDlmelRiVjdYazhaSVIweUk3NVhyX3o0TkNhTndtSl9hakVhOHBhME5lZC12UXlsekRBdWNZNkVLY3o2SFhnUGNzRXNJa1owZG82WV90YXJ3MllrY2FPVWE4aG1pWHJVcHBHNFpUa2NocnM?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPU2twaWphWElCX2ItWVk3U09memRSanFIU0ZKRS1CSHdpaVNXUXlvckp4N284RV9DYnh6UWNzZ3JKTUY3TVdRUVZZVW9wYlNxOWtEOU5uN0FrQXBzY3R0Qi10and2b3pHdWw1bHV0LUx1enQzSzZFUkN2Z3FZbXJsNU5lNlFiZw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNMkNpX3dfUFpXMzllUDRtZGk4QnFiWDhUTks2Rkpvbk5pTUJqNUFlUlg1NFBYc1VialNDbGlneFFaSHZvd2tFa0FHUDgtVW95SU1QZGZCVktoeXVoMW5VZlduQXR2REFoQ1ZRZkMyTk5nMFp6TlhFTU5wb20xcnU4SHRVeTBmMVFXVVdKNGRMN3FkdkRBalNJ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
