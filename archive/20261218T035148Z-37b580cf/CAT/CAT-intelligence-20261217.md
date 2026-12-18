# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:58:58.267352+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 9, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 569.6400 |
| Return 1D (%) | 4.5921 |
| Return 1W (%) | 7.4387 |
| Return 1M (%) | -0.2015 |
| Return YTD (%) | 0.2818 |
| Return 1Y (%) | 2.2414 |
| Annualized volatility (%) | 43.5040 |
| Beta vs SPY | 1.7817 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2683 |
| Downside deviation (rf=0, %) | 30.8253 |
| Sortino (rf=0) | 0.3786 |
| Historical VaR 95% (1D, %) | 4.4448 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6470 |
| Tracking error vs SPY (%) | 35.3962 |
| P/E (trailing) | 21.37 |
| P/B | 12.13 |
| EV/EBITDA | 17.63 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 17.72 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.52 |
| MA50 | 621.4985 |
| Close vs MA50 (%) | -8.3441 |
| MA200 | 784.0818 |
| Close vs MA200 (%) | -27.3494 |
| RSI (14, Wilder) | 48.5454 |
| MACD (12,26) | -19.4443 |
| MACD signal (9) | -23.3860 |
| MACD histogram | 3.9417 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 569.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.5921 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.4387 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.2015 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.2818 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.2414 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5040 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8253 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3786 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4448 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6470 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.3962 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7817 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2683 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.7236 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5243 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.3749 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.5454 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.9417 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.3441 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -27.3494 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Summary: Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5>

### Caterpillar stock rises as Barclays upgrades shares, cuts price target to $625
- Summary: Caterpillar stock rises as Barclays upgrades shares, cuts price target to $625
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOcExiRjN3TjQwaUxEVXZLT3BJWFJ5ZjI3ZVdBUnRVMW9xMTR2NFhMLVlIZEpydEVzd013MWNYLTZjVlYybGgwWTU1anZyaUotNERlVzFJZkd1c2ltZFJBUHppS3JQdVotTGdjWFJsZVFPb2RiYnJVNFMwZXhOSlpCNTBFbGJtVFZVRDlTTkFSRmlWQVU1ZDZtVllpeGV2eFNUQTBsT3h5dDZvU1NfeGcwM19UcmxBS1FfemM3aHIta0hhWGJTU0JqQ3VreGUtUQ?oc=5>

### Caterpillar Inc Stock (CAT) Moved Up by 4.18% on Dec 17: What Investors Need To Know
- Summary: Caterpillar Inc Stock (CAT) Moved Up by 4.18% on Dec 17: What Investors Need To Know
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPUElxTmhmLXVoVlBPQXNkV29ndFpzY2NOWk1MVk90aTN2M0Nud1F4Y0laMWFDLXJ3ZUQ3VVVoVDJ4TTN3bHQ5aUdocGV3YXVmU2dfWVRvd0YtcU1lRFdaR3p3eENWOFV1N0x4SDhKYnNoa1NUcHZVVTZncGpNejJGUlF4WlZfY0VxSGc?oc=5>

### Caterpillar upgraded by Barclays with a new price target
- Summary: Caterpillar upgraded by Barclays with a new price target
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5>

### Caterpillar (CAT) Stock Still Looks Cheap Following Its 190% Run
- Summary: Stock appears undervalued after a strong run, suggesting potential upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5>

### Caterpillar has struggled recently. Barclays says it's a buy heading into 2027
- Summary: Barclays upgrades Caterpillar to buy, citing long‑term upside despite recent struggles.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE5BWlJWcV9vVEwybm9XQTJ1QXI4OGkzVWQ3VWkySFFKYVdCaFhnUFJfdklhNDdVRGg3Wm9zTUhoWkNfT0Ewc3VCX0ZKZ0pCb05hVmhwbWt1NTR6MklhTXg3bl8yN1pacENKTzh3U0hJM0dqVUtiZHZGMG14VQ?oc=5>

### Why Is Caterpillar (CAT) Stock Up Today? Barclays Upgrade to Overweight
- Summary: Barclays raises Caterpillar to overweight, boosting investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5>

### Can Caterpillar Stock Jump 50%?
- Summary: Speculation on a potential 50% rally for Caterpillar shares.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOSnE2cmhwOEhFTnZ4UURNcFNzWUJ2aTdvYW1FMUN6bU1YSXFiYktIdzhhakNnNVBkQ19zV3dxOEhiQjJwUWJ6U2RCYkNNMkFhSE0yaUVlbFBDWEZWWDVmeFJYZ1BrMUxMNDJIN1dBZHdNcVpIbndGQVNXcVZGbnlLOWZUUjhBU0tRRTV2cGpzSWlwNTM2enc?oc=5>

### Caterpillar Inc. (CATP34.SA) stock price, news, quote and history
- Summary: Provides historical price data for Caterpillar shares.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiaEFVX3lxTFBXOHc4dGVGdGxXallJcW9YWjJqM093MWtkaWJFOVZaTmxWallJY05IR3lrY2NjS1FCMDBDNVBUczVTbHhOcjRZVjhyTHpUbEVJNTk2ai1aYTdhQ3g1blJoZGhzcWhJSHNL?oc=5>

### Why Is Caterpillar Stock Climbing Today?
- Summary: Explores reasons behind Caterpillar's recent price increase.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5>

## HEADWINDS

### Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Summary: Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5>

### Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Summary: Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5>

### CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Summary: CAT Falls Below 50-Day SMA: Is It Time to Hold or Exit the Stock?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5>

### Caterpillar (CAT) Stock Is Down 6.5% Today: Data Center Backlog Questions
- Summary: Caterpillar (CAT) Stock Is Down 6.5% Today: Data Center Backlog Questions
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNRnFPQlYzaTVUaHlaUVBKNVNTd3hTYnFhNmQyNW1zcUZuTG1qckswMjAxYWR4NHFvS0cyenBRekJEUG40ZFRCY3ZKTlJwQzBKbk9GTlRqSXdtUUY3cFpCeTB4dHQ4R1h0RkNzUE5WYmk5SzAyTlowS2hndkV4elU5OEdWV3pacDNjODg3bFNKc1dENkh5TmVlLTB3RnNneTFlanNDc1ZSdkc1Y2s?oc=5>

### Is CAT Stock’s Drop A Bargain Or A Warning?
- Summary: Recent price decline raises concerns about potential downside risk.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5>

### Caterpillar (CAT) Up 4.6%, GF Value Says Overvalued
- Summary: Stock gains offset by analyst view of overvaluation, indicating mixed outlook.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQdE1Ja0VJRy1MX0ZUMGRIcUVxMzBic1JPaE9HYjFIalh5ZzgwUzRlRWt1N3FTb2RFaThwQUJselNuMm1RenpEN1BmNVlZcFdUZU1lMl9HR2ZqTjk3bmpMRUVUa2N1anJrVEFBRktkNEpUYzRka2tSM0oyVlRmWlhvLU9heGNXWDVjLU9VbUFR?oc=5>

## CATALYSTS

### Caterpillar (CAT) Stock Sees Modest Fair Value Cut As Analyst Views Split
- Summary: Caterpillar (CAT) Stock Sees Modest Fair Value Cut As Analyst Views Split
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5>

### Why is Caterpillar stock climbing today?
- Summary: Investors question recent price rise, seeking underlying drivers.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPN0pnRXN3TlF5d05OcDUxZkQ0WjA4RGFNTFlCaGdaYlRkNWRPSGpzb0NPSWI5Y05pWUs3UVY3aWo5UkphTi1RY3gwb3A3WHVKWnZCdkNZX1BXdEdKNTg3ZzJNS203ZlNIa1FYT3A3SUVZVkxPOVBuVGdXd29leUMyNFJMSXl4eEVKeFFwcFdLSWFaZVo3VkZtQUdZamUtS295eVhv?oc=5>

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
| **CAT** | **21.37** | **12.13** | **17.63** | **17.30** | **260,663,951,360.00 USD** | **2.24** |
| DE | 34.18 | 5.86 | 24.71 | -1.80 | 165,420,580,864.00 USD | 29.01 |
| CNH | 54.57 | 1.82 | 35.49 | -1.00 | 18,403,000,320.00 USD | 18.26 |
| CMI | 17.69 | 4.48 | 12.05 | 13.50 | 59,629,248,512.00 USD | -11.14 |

Peers fetched as_of: 2026-12-17; CAT reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOcExiRjN3TjQwaUxEVXZLT3BJWFJ5ZjI3ZVdBUnRVMW9xMTR2NFhMLVlIZEpydEVzd013MWNYLTZjVlYybGgwWTU1anZyaUotNERlVzFJZkd1c2ltZFJBUHppS3JQdVotTGdjWFJsZVFPb2RiYnJVNFMwZXhOSlpCNTBFbGJtVFZVRDlTTkFSRmlWQVU1ZDZtVllpeGV2eFNUQTBsT3h5dDZvU1NfeGcwM19UcmxBS1FfemM3aHIta0hhWGJTU0JqQ3VreGUtUQ?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPUElxTmhmLXVoVlBPQXNkV29ndFpzY2NOWk1MVk90aTN2M0Nud1F4Y0laMWFDLXJ3ZUQ3VVVoVDJ4TTN3bHQ5aUdocGV3YXVmU2dfWVRvd0YtcU1lRFdaR3p3eENWOFV1N0x4SDhKYnNoa1NUcHZVVTZncGpNejJGUlF4WlZfY0VxSGc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQdGhKMUFwRjZQNWFLM2ZRVkdwVmZjWUxnN1BVOXhELTVmdEVZb0tfNHh1OUFubVFmQk9SMXN1NXlobDJRczZXNDdFbGJqOURsc2luYms5N09iY095WlFuTnZQRTk4c0JjclIwV1d0TkJwSzNodGVIZVpBVU5tYllMdUlDa19iSE5HZXl4VXNKaHh6TzBOUW5GTE9vVkgzMGlN?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE5BWlJWcV9vVEwybm9XQTJ1QXI4OGkzVWQ3VWkySFFKYVdCaFhnUFJfdklhNDdVRGg3Wm9zTUhoWkNfT0Ewc3VCX0ZKZ0pCb05hVmhwbWt1NTR6MklhTXg3bl8yN1pacENKTzh3U0hJM0dqVUtiZHZGMG14VQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOSnE2cmhwOEhFTnZ4UURNcFNzWUJ2aTdvYW1FMUN6bU1YSXFiYktIdzhhakNnNVBkQ19zV3dxOEhiQjJwUWJ6U2RCYkNNMkFhSE0yaUVlbFBDWEZWWDVmeFJYZ1BrMUxMNDJIN1dBZHdNcVpIbndGQVNXcVZGbnlLOWZUUjhBU0tRRTV2cGpzSWlwNTM2enc?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTFBXOHc4dGVGdGxXallJcW9YWjJqM093MWtkaWJFOVZaTmxWallJY05IR3lrY2NjS1FCMDBDNVBUczVTbHhOcjRZVjhyTHpUbEVJNTk2ai1aYTdhQ3g1blJoZGhzcWhJSHNL?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPYWJTUVctVUdXbEg0NG01aDBRVHJJd1NDei1uSk01ZFVPNjIyWlg1ckxwa3oyMjQyZVBOYTdYT3ppWTNibU5QeVoxeUdyRnMyZUd0U1lKQWpxS05ZTTYwZEtUSmlKQjZCY2VFdWhPYW56aHhTNmx6TWRueFUzd0IwZjlIckNacHU0d3NRNnNCVThxRF9qNVM3MG5pRXhNZw?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEhmaGpNNlduWjdkdjdWRldxNGNiOXIxMm53MkF4enBtcUZmMmRINnYwRXlSbWEwNm1MX19nQjlqck1zUWFrYWxRVmdiYnJoMlJZenhVZi1QMW9VejFRNmVxdVktVGRFazIxbTlMb1BzblEwNnFRdGlFSzZibnE5em9Kb2k1VXJRZi1fb2liMHo0dU1vQjRuTHU1TjVJRUU2VWh3WWlYd0ZhUDhCQ3FGTTQta0VXRFh1cUE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNRnFPQlYzaTVUaHlaUVBKNVNTd3hTYnFhNmQyNW1zcUZuTG1qckswMjAxYWR4NHFvS0cyenBRekJEUG40ZFRCY3ZKTlJwQzBKbk9GTlRqSXdtUUY3cFpCeTB4dHQ4R1h0RkNzUE5WYmk5SzAyTlowS2hndkV4elU5OEdWV3pacDNjODg3bFNKc1dENkh5TmVlLTB3RnNneTFlanNDc1ZSdkc1Y2s?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQdE1Ja0VJRy1MX0ZUMGRIcUVxMzBic1JPaE9HYjFIalh5ZzgwUzRlRWt1N3FTb2RFaThwQUJselNuMm1RenpEN1BmNVlZcFdUZU1lMl9HR2ZqTjk3bmpMRUVUa2N1anJrVEFBRktkNEpUYzRka2tSM0oyVlRmWlhvLU9heGNXWDVjLU9VbUFR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNeGJBNlhpOVYxYnZCRHpscEFmVm5JcDRhVi1pNUNJemkxZlpydmx0X3RNNFBMOUxMa1FabHE4azJpOWpmaHA3UlRFbzM3dW90N0dCVTNDNmhBOG8zZW5Ld0Vqbjliam1VQlZRb3BpSmxDMG5lNFVBRHFldjF4YkpCY2p3dVJ0aFdldlpjdlk1U1M4Y1JoeUVlRGJaVElCVms?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPN0pnRXN3TlF5d05OcDUxZkQ0WjA4RGFNTFlCaGdaYlRkNWRPSGpzb0NPSWI5Y05pWUs3UVY3aWo5UkphTi1RY3gwb3A3WHVKWnZCdkNZX1BXdEdKNTg3ZzJNS203ZlNIa1FYT3A3SUVZVkxPOVBuVGdXd29leUMyNFJMSXl4eEVKeFFwcFdLSWFaZVo3VkZtQUdZamUtS295eVhv?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPMk5HNlJ2dElYRVlyNlhvVGVmb1A5TXFUUVdBaUtQMUs0ZThxU3phcXZiNnRCQjkxZ25zRzAzcGpZVHZjNXNwdVJFYWtYWG44Vy1ONGZTSEExWkEzQlM2OFN2TW1IcUE0aHQxT05HU0JIMFVTazJOcDJKQm5rbFI3WU5lMWpURWNkX0hKMVdHTExQRnlxT2xtOVdPb2haYmlZbUp1RnBCa0E2NXpLWmE2ckdIVkFzakY0OGJKcEFELWxubjFESmRBb1Z3?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOczNRX1VLYk5xOTlRbExzUjRuZTNrc1dNR0xhME8zd3paaF9BekhLcGU3eFY2SW9XQ2dpLWhTS0hEcEh0VFZUSU9WSUpCajB1WVdtWFdhWFlkUVdfRHdncmN6SWhkMXRfanFTSEZ6RUc3NEs3LWZlRENsRktPbXJxQkdRZHNPeUdla3JqTUxESjAwcHAzd0t5dko3Ri1zN0lNeFhwN3FBWmhBaUx0RlQ3bWV6TkFJS3BQSEhMdG44QzdCWGlPSURF?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSnFtUklEaGJ6c0h1MmZRT2dHbkdkR3pwNUxjeFVtUk1XanI2Zm1QX1FWZUlpTmdDbFA1aGt5ejVlam5fa0RKanVhckNodnF3UXVIQ053aDc1RUFoS2xFMUtZOUt4bWFkWDBRMkU1akJNUlkwWmloM0pCcHhPbmJBU3Z6bmU5OUtUUTZ0Tmh5SVp6RG5vMkZ5aFVJa2RVa2VX?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
