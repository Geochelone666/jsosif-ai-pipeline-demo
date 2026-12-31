# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:05:57.203835+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 8 named publishers; 7 exact duplicates; 16 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 308.2200 |
| Return 1D (%) | -0.9544 |
| Return 1W (%) | -0.2492 |
| Return 1M (%) | -4.3716 |
| Return YTD (%) | -2.5026 |
| Return 1Y (%) | -2.8643 |
| Annualized volatility (%) | 22.7029 |
| Beta vs SPY | 0.7740 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.0152 |
| Downside deviation (rf=0, %) | 16.6511 |
| Sortino (rf=0) | -0.0207 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5414 |
| Tracking error vs SPY (%) | 19.4216 |
| P/E (trailing) | 12.93 |
| P/B | 2.33 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.04 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 322.9122 |
| Close vs MA50 (%) | -4.5499 |
| MA200 | 324.7374 |
| Close vs MA200 (%) | -5.0864 |
| RSI (14, Wilder) | 44.9833 |
| MACD (12,26) | -3.8005 |
| MACD signal (9) | -5.7041 |
| MACD histogram | 1.9036 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 308.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9544 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2492 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.3716 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.5026 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.8643 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7029 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6511 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0207 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5414 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4216 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7740 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0152 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0392 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.9287 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.9833 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.9036 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.5499 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.0864 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase's Preferred Stock Series EE Yield Pushes Past 7%
- Summary: Preferred stock yield surpasses 7%, boosting income appeal.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPU0h2QkhldHJ3SHlNZ0d1U0IwWGlHeWw2ZTl6QXpxZTZaNFdTTkNadUZ5SVFxX2liQ0VqMFJYSUtZOXFBX2paRU1uN1FfQWswTkYwdGtITFJWXzluVkZBZkFTSzFydVh3RmRIUU96SVN0aG1ER09PVi1RY0ZJLVVmR2kxcm1OZFU2dWpRR2hRY0E0dk1RdTB6ZA?oc=5>

## HEADWINDS

### JPMorgan's death cross arrives just as shares bounce (JPM)
- Summary: Technical death cross signals potential downside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPV2REVWpjUU9LSjFuYzRBRDc4YkxxTGwyVGpiR2twUHZ3dlc1LTRuSlpVdklWUm1jVVVBTm12SkMwc0xxbG5RVHZnbkpaQjQ0ejVmOEFhYzlaU2xRV3NQenJicS14bldtQUNINUZlTjE2ZzJjWW1WWGZHdy11ZzUxUzQwLWpsV19ydVpmQ2ozTy1JWlk?oc=5>

## CATALYSTS

### JP Morgan Chase & (JPM): JPMorgan prices notes tied to a volatility-targeted S&P 500 index
- Summary: JPMorgan issues volatility‑targeted S&P 500 notes.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVjliUm0za2F2MnBXWU9aRThvM2Y1RGd5ejl6Q0RfZmtZZWFhTWc2WXVWblF5ZHF2aWFNZVMxMzNUSUNVSEttNVVPOHFoSEJkQmpJQXl2MlVxYngtUEhuS1Z6VmVGYXBEaUlCMnVpbUtBSEZTVXNOTDlaRF8xc2UweHpURUZ3a0NtVXZHZU1R?oc=5>

### JP Morgan Chase & (JPM): Auto-callable notes tied to lowest of S&P 500, Nasdaq-100, AMZN
- Summary: JPMorgan offers auto‑callable notes linked to major indices.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOZU5UYUdNYk5QMklQVmlocTRlVGFnNUtfbUhrMjB2MjJtOEVQMnRhSTNGY25iOGpnc3pjbVJ5ZnFPRHhDRG92Z2FvTW1FZzZtTXM3TGlrLTdRbE1TUU1jYW1RUDdYbUtMa20xa2g1cFpEY2ZSUVk4SVNhSHo5MWpwUlBseWQwZ3V3MHNj?oc=5>

### Is JPMorgan Chase (JPM) a Bargain After 0.0% Drop?
- Summary: Analysts question JPM's valuation after a flat stock move, weighing potential upside for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPakkyb3dreGVJSW5STFJhbE0wUUgyMFZBRDZsemVGeFMtZEl1ekNPbTduWGdYZXRIMHpFQmVJbXRwa0lxUVB4UlR4cWJueW90ZF9qUFJPYjUwZHJlZG41eG9rOXVlZElQenpTY0RTZzFqMThZYnM2YUJZZWNGbzRQc2pSZ3huY3M0Yk1mVQ?oc=5>

### Too Late to Buy JPMorgan Chase (JPM) After 0.5% Rally?
- Summary: Post-rally, buying JPM may be too late, reflecting short-term market movement.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPS0VibjFSYl9tNy1mMEVtUjVvSEJuWU5rQURzWlVUNEZxNGd1Mk1SaE9DNm1lTTY3VnZlVHU4bENRc24wbUpyVnBsZTV3bHUtblNHUGY5MWw5SlAzbkNXM3ZsZmQzQkROS2RUWmFlYnctV183azNKYjJpVlZ1YkJzcmhNTWNTdG9hTEtHVGJGU3ExUQ?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JP Morgan filed SEC Form FWP, a regulatory filing.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNT25zT1h4eUl2cUFVVVpRSkFSRkpVOTJfV1dlSldwbEFBeXFrMjZ1bDZvZktuc2EyYUdRLTBVbG4wa1IyZXdEVGNBRHQ2MmxfLTNRYjBkNTF4X2JCZnAwUnJ4NVM2U3hMVEs4TGhveUpaLTVWVUpNQVh5cHJ0MGxsTnZGQ3ktVUpvOV9B?oc=5>

### JPM: SEC Form 424B3 filed by JP Morgan Chase & Co.
- Summary: JP Morgan filed SEC Form 424B3, a regulatory filing.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQRU83bjVleW9CUDFpYTN3bEFBTEJTeXJ1U3daWTk2eGUzak5KSjNBdVVTZmFVLWJDbkxId3FFZ0R0ZXV3NFEzVmtCNVU0MTBSVjE2M2M4c3ZHSU05c2MwemZqQ1JDNVVEcHpuUmtMSERiS3NFd01MR1llUEYzZTVwWkpwRWFZSWV0cjc0aDJR?oc=5>

### ETFs Are Buying JPMorgan Chase (JPM) on Dec. 28
- Summary: ETFs increased holdings of JPM on Dec. 28.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdDQ4dFhuTkRwZ2R4c3RFMFNwMlpPZ0NNY0FiZl9TOGNFY3ZsaFZ5bHJJeGRRLXlkcXR2X0xubTAyVm9IR2VMb25xR1k5NXp5R0N0bXJiQ3JSSFhZYjN5UzlZMU8wOFdRVnRUblo0MWZ0RUVORXJwMzVFZEMtWUxNbS0zclBLYnFXVzlJ?oc=5>

### JPMorgan Chase (JPM) Draws Focus As Sanders Revives 10% Card Rate Cap
- Summary: Policy revives 10% card rate cap, affecting JPM.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5IY19tbDVsOThkWENHdXU2bUgyT05Td1o0MzFFM0IyWWxERnpFSUlZWVBmMzM2N09yalgxYzduSnc2RGp0Y2NJTEVKcEw0RmItZThsRlRoNzk?oc=5>

## RISKS

### Could Credit Card Rate Cap Derail JPMorgan's NII Growth?
- Summary: New rate caps could reduce JPM's net interest income, threatening profitability.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQYlJpSkRESUpBa2o2WnZlMGhnS2MxTF9sVDMtQnNwZldVZ3lYY3NLNmM5MXpkV3psUzBoNTAyc0l6TWQ1ellmLVFJWEZQeGNSTWRkMTNQanNQTW9QNGc4ZjNaWXhWWHNHWHNDbGZJR1RmYjYyckViQVVkaFJyOVZwT1g3S25tSThROFZhNC16XzRINFJEMnBfTy15RGc4anN1emZSdjY4cEUzWDJJZGc2cg?oc=5>

### What JPMorgan Chase Stock Rate Cap Threat Means For Shareholders
- Summary: Shares face potential downside due to rate cap threat.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPMWtyWWR2cWluR0lfeVJLY2IwNTJOWjhDaFlxRVFKZWhmS0MyS1RtdTN5S2VpQ1lTSDRUSi00OUVwX0hxcFNrazJJOFpCWmFkLWl6UFdJWmFfd0pMMDZieUxmamd3eE41aTN6UHlnUmhNTXZkQVk3SmRFenQycHJKekc2R2FXaWNOVkxzMmdLeVNaZ3puODFlb1RGWjlxSG1sazRjd2JpTUhOdEtUNmQ4Wk8xWjcwekoyS202QlNTbWFvZkM4M0HSAcsBQVVfeXFMTVoxTVZUQlY3VXp0amlwaE1Ua3V6NVNFVUtMZVVZVzFqdFF5SVpTcTF5UEJ1U0pJTHFjd0FuNXc5UUU3STFWYmh4X2tzbVZTTjZLVE9PSjhQelFzMFZYaGl2cVBPaTRnUmhlX2pIVkphSjlUNHBFc0hETFAtWThDQUZjbkM4QVA3c2JObWJXeFRybTVaN0YwVjZHQWF3VHNGeG5BblViN2JDa2YtNTIwVWxNLXFOdWlaLVh1WmFRUnBIWHZSTVVIelc3aXc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.93** | **2.33** | **N/A** | **10.20** | **818,512,003,072.00 USD** | **-2.86** |
| BAC | 11.15 | 1.19 | N/A | 3.40 | 322,239,758,336.00 USD | -13.58 |
| C | 10.78 | 0.96 | N/A | 8.00 | 183,148,380,160.00 USD | -3.64 |
| WFC | 11.01 | 1.48 | N/A | 0.40 | 235,585,224,704.00 USD | -14.91 |

Peers fetched as_of: 2026-12-30; JPM reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxPU0h2QkhldHJ3SHlNZ0d1U0IwWGlHeWw2ZTl6QXpxZTZaNFdTTkNadUZ5SVFxX2liQ0VqMFJYSUtZOXFBX2paRU1uN1FfQWswTkYwdGtITFJWXzluVkZBZkFTSzFydVh3RmRIUU96SVN0aG1ER09PVi1RY0ZJLVVmR2kxcm1OZFU2dWpRR2hRY0E0dk1RdTB6ZA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPV2REVWpjUU9LSjFuYzRBRDc4YkxxTGwyVGpiR2twUHZ3dlc1LTRuSlpVdklWUm1jVVVBTm12SkMwc0xxbG5RVHZnbkpaQjQ0ejVmOEFhYzlaU2xRV3NQenJicS14bldtQUNINUZlTjE2ZzJjWW1WWGZHdy11ZzUxUzQwLWpsV19ydVpmQ2ozTy1JWlk?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVjliUm0za2F2MnBXWU9aRThvM2Y1RGd5ejl6Q0RfZmtZZWFhTWc2WXVWblF5ZHF2aWFNZVMxMzNUSUNVSEttNVVPOHFoSEJkQmpJQXl2MlVxYngtUEhuS1Z6VmVGYXBEaUlCMnVpbUtBSEZTVXNOTDlaRF8xc2UweHpURUZ3a0NtVXZHZU1R?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOZU5UYUdNYk5QMklQVmlocTRlVGFnNUtfbUhrMjB2MjJtOEVQMnRhSTNGY25iOGpnc3pjbVJ5ZnFPRHhDRG92Z2FvTW1FZzZtTXM3TGlrLTdRbE1TUU1jYW1RUDdYbUtMa20xa2g1cFpEY2ZSUVk4SVNhSHo5MWpwUlBseWQwZ3V3MHNj?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPakkyb3dreGVJSW5STFJhbE0wUUgyMFZBRDZsemVGeFMtZEl1ekNPbTduWGdYZXRIMHpFQmVJbXRwa0lxUVB4UlR4cWJueW90ZF9qUFJPYjUwZHJlZG41eG9rOXVlZElQenpTY0RTZzFqMThZYnM2YUJZZWNGbzRQc2pSZ3huY3M0Yk1mVQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPS0VibjFSYl9tNy1mMEVtUjVvSEJuWU5rQURzWlVUNEZxNGd1Mk1SaE9DNm1lTTY3VnZlVHU4bENRc24wbUpyVnBsZTV3bHUtblNHUGY5MWw5SlAzbkNXM3ZsZmQzQkROS2RUWmFlYnctV183azNKYjJpVlZ1YkJzcmhNTWNTdG9hTEtHVGJGU3ExUQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNT25zT1h4eUl2cUFVVVpRSkFSRkpVOTJfV1dlSldwbEFBeXFrMjZ1bDZvZktuc2EyYUdRLTBVbG4wa1IyZXdEVGNBRHQ2MmxfLTNRYjBkNTF4X2JCZnAwUnJ4NVM2U3hMVEs4TGhveUpaLTVWVUpNQVh5cHJ0MGxsTnZGQ3ktVUpvOV9B?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOVi02dzFOLVRZTzV6dXZOc295WjYteUI3Qkw5MTV5VGtRMlJqMlF2ZURBUVQwb0x1YmxmSWJzbHU4RXV1R0toYUg1UVEzVkIzSm1OeDBSaGZxTGp4cnBNcUhISjExYmJTV3NjQkpEX0FvSE51S0dqMmtoN3ltcU9XeWJfVjZVTDJveUpB?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQRU83bjVleW9CUDFpYTN3bEFBTEJTeXJ1U3daWTk2eGUzak5KSjNBdVVTZmFVLWJDbkxId3FFZ0R0ZXV3NFEzVmtCNVU0MTBSVjE2M2M4c3ZHSU05c2MwemZqQ1JDNVVEcHpuUmtMSERiS3NFd01MR1llUEYzZTVwWkpwRWFZSWV0cjc0aDJR?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNWFpWYTRtcGtXeGFlNXZQdUNjU0pZTGw3TFJNRUwwQ2g0OEFDY0xtVzRQVjR3RzBVc0ZTOUtKa1RGYk43WjJWYTJ0V2FYRmNkTDg0NEI1azJyY3ZSV3JUYnFaNnVWYkZEWHhBVnpWMG82aU1rNUJxYUo1UVFNRXFnT25SWS1CMWMwd2FZNEF3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdDQ4dFhuTkRwZ2R4c3RFMFNwMlpPZ0NNY0FiZl9TOGNFY3ZsaFZ5bHJJeGRRLXlkcXR2X0xubTAyVm9IR2VMb25xR1k5NXp5R0N0bXJiQ3JSSFhZYjN5UzlZMU8wOFdRVnRUblo0MWZ0RUVORXJwMzVFZEMtWUxNbS0zclBLYnFXVzlJ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5IY19tbDVsOThkWENHdXU2bUgyT05Td1o0MzFFM0IyWWxERnpFSUlZWVBmMzM2N09yalgxYzduSnc2RGp0Y2NJTEVKcEw0RmItZThsRlRoNzk?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQYlJpSkRESUpBa2o2WnZlMGhnS2MxTF9sVDMtQnNwZldVZ3lYY3NLNmM5MXpkV3psUzBoNTAyc0l6TWQ1ellmLVFJWEZQeGNSTWRkMTNQanNQTW9QNGc4ZjNaWXhWWHNHWHNDbGZJR1RmYjYyckViQVVkaFJyOVZwT1g3S25tSThROFZhNC16XzRINFJEMnBfTy15RGc4anN1emZSdjY4cEUzWDJJZGc2cg?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPMWtyWWR2cWluR0lfeVJLY2IwNTJOWjhDaFlxRVFKZWhmS0MyS1RtdTN5S2VpQ1lTSDRUSi00OUVwX0hxcFNrazJJOFpCWmFkLWl6UFdJWmFfd0pMMDZieUxmamd3eE41aTN6UHlnUmhNTXZkQVk3SmRFenQycHJKekc2R2FXaWNOVkxzMmdLeVNaZ3puODFlb1RGWjlxSG1sazRjd2JpTUhOdEtUNmQ4Wk8xWjcwekoyS202QlNTbWFvZkM4M0HSAcsBQVVfeXFMTVoxTVZUQlY3VXp0amlwaE1Ua3V6NVNFVUtMZVVZVzFqdFF5SVpTcTF5UEJ1U0pJTHFjd0FuNXc5UUU3STFWYmh4X2tzbVZTTjZLVE9PSjhQelFzMFZYaGl2cVBPaTRnUmhlX2pIVkphSjlUNHBFc0hETFAtWThDQUZjbkM4QVA3c2JObWJXeFRybTVaN0YwVjZHQWF3VHNGeG5BblViN2JDa2YtNTIwVWxNLXFOdWlaLVh1WmFRUnBIWHZSTVVIelc3aXc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
