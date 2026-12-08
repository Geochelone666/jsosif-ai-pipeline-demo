# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:44:41.005548+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 17, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 314.7800 |
| Return 1D (%) | -0.9659 |
| Return 1W (%) | -2.3363 |
| Return 1M (%) | -5.8926 |
| Return YTD (%) | -0.4275 |
| Return 1Y (%) | 1.8418 |
| Annualized volatility (%) | 23.0841 |
| Beta vs SPY | 0.7593 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.1926 |
| Downside deviation (rf=0, %) | 16.8236 |
| Sortino (rf=0) | 0.2643 |
| Historical VaR 95% (1D, %) | 2.4568 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4984 |
| Tracking error vs SPY (%) | 20.3424 |
| P/E (trailing) | 13.20 |
| P/B | 2.38 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.26 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 331.8878 |
| Close vs MA50 (%) | -5.1547 |
| MA200 | 323.5317 |
| Close vs MA200 (%) | -2.7050 |
| RSI (14, Wilder) | 37.3713 |
| MACD (12,26) | -4.9644 |
| MACD signal (9) | -4.4790 |
| MACD histogram | -0.4854 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 314.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9659 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.3363 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.8926 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.4275 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.8418 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0841 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.8236 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2643 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4568 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4984 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3424 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7593 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1926 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.2639 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.2039 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.3713 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4854 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.1547 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.7050 -> Slightly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Summary: JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5>

### JPMorgan (JPM) Has Been Hard to Ignore as Hedge Funds Remained Keen on Dow Jones Stocks
- Summary: Hedge funds show strong interest in JPM, boosting market perception.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOQVlMcVlrRVEyOEx1QUc1cE8wanFrZGMxLWRrSjBrdTdhaTdGVHc3czBJUXlHVTg1MHFtSTdaZC1wR0l5WVlkU05BY1dCOHJVQ1BqWjRqaXd0U1FXOFRlZVNQTl9Oa2hOX3VuVHZ3TkltYTBEVlZ2ODBfTXc4eF8xZ21jUGhUdGFNWnpoSHhWS1hTTHhuaHd2SGFVbw?oc=5>

### JPMorgan said to be in talks with AI firms for card integration into personal agents (JPM:NYSE)
- Summary: JPMorgan is exploring AI-driven card integration, potentially enhancing customer experience and revenue streams.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5>

### Former House Speaker Paul Ryan joins JPMorganChase's board
- Summary: Paul Ryan's board appointment may strengthen JPMorgan's governance and political connections.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5>

### JPMorgan Chase (JPM) Names Bregje De Best As Next CFO
- Summary: New CFO Bregje De Best could bring fresh financial leadership to JPMorgan.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5taTJ3M3d4b2VNY2N6YVAxMFNsTEFyNEhVMTVTLUpGa05BMlcxYkVCZ2JVQ2JZbkNOTnlBSmlqMi1DZUJ5emtFOC1VYm5FTUZJdlZEYUttNzQ?oc=5>

## HEADWINDS

### JPMorgan Chase & Co. (NYSE:JPM) Shares Down 1% - What's Next?
- Summary: JPMorgan Chase & Co. (NYSE:JPM) Shares Down 1% - What's Next?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOV1RCRDR2akxTR09JaXMtZl9obTNsLWZCb2FaLXJEVWxmcHR3eHplNTJsNFA1UUxyU09ocVFHcVZYUl9hUVBJUmZPWGpYM1diSzhQeWZFR1lkZ1BKbnZqR1NuQmVhQ1hkdldLbU83ZElKVkdZSHNyLUNlQk1ZQ3F5d1dMc2MtR2hrQWdkOFIwYTZveS1hNVlfbDhPeUpfZmRveDJUX09sRXlEMjBpUGE2VQ?oc=5>

### JPMorgan Chase (JPM) Stock Could Trade Below Fair Value Today
- Summary: JPMorgan's stock may be undervalued today, indicating potential short-term market weakness.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPbElvRVdDWnNod0VaVktFZnlQcjE0R1A5c0tJMDZ2UGJiR21LVE9KbDlLTW1CNXpFdU1sU09oQVZuaVpYY0Z4dG9zN0RjMlZ6X3FQcW1NaDJfaU5DSEhuc2xtaVR4S0E1dXpQbUkzbkMwbmNPbkJSbl94bWNfVDlzbHRrYXhsN0xrQWp0QnBIeFBpd05KT0p2cXpaUUZ3VUpFMGdOd3Vfbi1jd0Y4dTJUZXo2ZS1HNXhKR3ZNSWprU1drbThrWGVJY3J30gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5>

### Former House Speaker Paul Ryan takes a seat on the Risk Committee at JPMorgan Chase (JPM).
- Summary: Paul Ryan joins JPM's Risk Committee, a personnel addition.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTTg5UlNYcHhodEl4SG5VaktIT0paWGxvNFRfQ2ZSaGRTUW9HN0hLVm9kd0lSN2c3c1lya21xdUR6Z0tQdldOZDlCT0ZuS1hpb25vZThlbE5xeVpOaVJWUVAtdElYWldhR25xVXp1Qzlac1Y3ak8tV0xDaGstUDY0dWkxTTJQM2M0OUdFS05BQnFTRjJYXzdfT0JyaHdNMUx3dVFyWm5nTjQ?oc=5>

## CATALYSTS

### JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Summary: JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5>

### JP Morgan Chase & Co. (JPM) Stock Forecasts
- Summary: JPM releases a stock forecast, projecting future performance.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5>

### JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?
- Summary: JPM issues fresh bonds, potentially affecting capital structure and valuation.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5>

### JPMorgan Chase (NYSE:JPM) Stock Dips After Bank Taps Bregje de Best as Next Finance Chief
- Summary: Stock price fell following announcement of new finance chief.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5>

### JP Morgan Chase & (JPM): Amazon-linked notes due June 2028 with 24.65% minimum return
- Summary: JPM issues Amazon‑linked notes maturing June 2028 with a 24.65% minimum return, expanding its debt portfolio.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxObjB1VGl5Y0NGWWcyNEF4VlRsb2lyaHJ0ZWZDVEVDbnpxMzNrZjlNdVNDd2V1M0xLVEctcFBoZ216RjN0TjgyWHJycm4wQVVhR0N0RkNVYVRuUlR3RVdqWkEtXzdRNjBUUWtwUmdWaGxGVWtIOXRLSHB5c2QyMy1LRVpQSExfRUlTclNj?oc=5>

### JP Morgan Chase & (JPM): Notes linked to lowest of three indices, due June 2031
- Summary: JPM issues notes tied to the lowest of three indices, due June 2031, adding a new structured debt product.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQalh5RXhxVmN3cHhuMlh0a3lCYjVId1R4YWJCdGF1NGNFUWpEYU9SS3cxaGxxbktORU0tU29WN3RmOXVlbW1zNzQ2ckx5RTVyZEhkQnFfSHE2c3FZQmIzaDFkRFpHX1hvMnhDcUlQdXgtSkp1NmZQcWladFFQS1ZEQkxVQTFiSmVFdnE0?oc=5>

### JP Morgan Chase & (JPM): JPMorgan notes tie payouts to three indexes, 30% buffer
- Summary: JPMorgan introduces structured notes tied to three indexes with a 30% buffer.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeWdfcEpYVHZCQnFSM29Cd3RWX2ZGTzh2TXFZd3NHMlEyc09JclFLQjVyajNvY0lRa3ZNcGVMUGRaU241ZnZaZGxSWWxNZGFLWTM2U09JeF85SUY0eG04WTJvSmc3MjZlWC0wUk9KaTVLZjdsY05mUEcxdXNwYVJKNFZnSUtMa0dnN3BJ?oc=5>

### JP Morgan Chase & (JPM): Structured notes tied to three indexes offer at least 9.25% a year
- Summary: Structured notes linked to three indexes provide at least 9.25% annual return.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeDFkb2F5UHVsLURGeUptTGNFTWRhbW5jWmxDOFJqWncweTItUDJFdkJybk9oMjB1czU4MVBDNmNPSFkzQVhxbFcwUUF0c0NranlEY0xTTl92WGVxSk9OQ2NEa0I2Wk5qbHRHeUpTZGQwV0hJQ1JleFVHNVZRQjFXQzhESHlmMkFmN19N?oc=5>

### J.P. Morgan says investors may need to shift between public and private markets
- Summary: J.P. Morgan advises investors to consider moving between public and private markets.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQVWNxWTBLbTZjVEhZTzdLNTZJMWRqSlNIS3dldmtxWEhjSlhLVkJpUlROeWk5MXBDeFYzcmNiMFlxNjk4NkV0MEZvM3g5eG5xZkFRMmFhM1k2S3o5NkdHMzZFQUpOZG5xem5qbDY1VGhoam5FMXhBUnE4Y2QzVTl2cU9xYzNvTTFzTUhYV0lVVUtLLTJCTjd2RVR2UDdKdmpuNlczb0FIRlVpUm5ndWlR?oc=5>

## RISKS

### How JPMorgan Chase Would Fare in a Recession, Based on Its 2026 Fed Stress Test
- Summary: Analysis predicts JPM's performance under a recession scenario using 2026 Fed stress test data.
- Date: 2026-12-03 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPM filed a SEC Form FWP, indicating regulatory reporting activity.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRzg2ak1pa2s4RmlmaWtKeGdpM3hKV3BJRUZGZEpGMnIydnltbFNMVnd2Mi1QT0NoTmY4Q1EyWnJNdnFYemtNTDMxQXk5aEFXcnhJR0xaUDh0b0I0SjYwdU9LN2lnLWQyT08yZHlqc3R0LVhydzR1dmpNZXhkR1FuaXBIcnNMaFB0U0xn?oc=5>

### JPMorgan Chase (JPM) CEO Jamie Dimon Warns of More Outages as Companies Update Systems to Prevent AI Cyberattacks
- Summary: CEO warns of increased outages amid AI cyberattack prevention efforts.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxPb250MmVfR1k0V2loVjkzN3RWNm1lUGx6UmJaUGtLZ1dCdjVhd1Rya3ZndkxTMmV3OHM2dGJLR245MGxJNVE4YlkzNERlV3VfM21pZUM1T21BcEI1YndvZzJEZXIydkVQazFaWUhUYkp2cXFad1gzVk9LTm0zY2pDY1BCTUpCbkxPaDZlMXA0OXpTa0dUVHNPMGdodWd5ZldPQ1Jta0NzNDI5OG9yeWhLWkk2bjBxZW1PeWMtNW9PU0FLUEZzc2djRmlrTUM2Y0ZLLUNnYmtVQUY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.20** | **2.38** | **N/A** | **10.20** | **835,932,782,592.00 USD** | **1.84** |
| BAC | 11.11 | 1.19 | N/A | 3.40 | 321,135,738,880.00 USD | -11.76 |
| C | 11.23 | 1.00 | N/A | 8.00 | 190,745,755,648.00 USD | 8.03 |
| WFC | 11.20 | 1.51 | N/A | 0.40 | 239,697,739,776.00 USD | -9.11 |

Peers fetched as_of: 2026-12-07; JPM reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOQVlMcVlrRVEyOEx1QUc1cE8wanFrZGMxLWRrSjBrdTdhaTdGVHc3czBJUXlHVTg1MHFtSTdaZC1wR0l5WVlkU05BY1dCOHJVQ1BqWjRqaXd0U1FXOFRlZVNQTl9Oa2hOX3VuVHZ3TkltYTBEVlZ2ODBfTXc4eF8xZ21jUGhUdGFNWnpoSHhWS1hTTHhuaHd2SGFVbw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5taTJ3M3d4b2VNY2N6YVAxMFNsTEFyNEhVMTVTLUpGa05BMlcxYkVCZ2JVQ2JZbkNOTnlBSmlqMi1DZUJ5emtFOC1VYm5FTUZJdlZEYUttNzQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOV1RCRDR2akxTR09JaXMtZl9obTNsLWZCb2FaLXJEVWxmcHR3eHplNTJsNFA1UUxyU09ocVFHcVZYUl9hUVBJUmZPWGpYM1diSzhQeWZFR1lkZ1BKbnZqR1NuQmVhQ1hkdldLbU83ZElKVkdZSHNyLUNlQk1ZQ3F5d1dMc2MtR2hrQWdkOFIwYTZveS1hNVlfbDhPeUpfZmRveDJUX09sRXlEMjBpUGE2VQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPbElvRVdDWnNod0VaVktFZnlQcjE0R1A5c0tJMDZ2UGJiR21LVE9KbDlLTW1CNXpFdU1sU09oQVZuaVpYY0Z4dG9zN0RjMlZ6X3FQcW1NaDJfaU5DSEhuc2xtaVR4S0E1dXpQbUkzbkMwbmNPbkJSbl94bWNfVDlzbHRrYXhsN0xrQWp0QnBIeFBpd05KT0p2cXpaUUZ3VUpFMGdOd3Vfbi1jd0Y4dTJUZXo2ZS1HNXhKR3ZNSWprU1drbThrWGVJY3J30gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTTg5UlNYcHhodEl4SG5VaktIT0paWGxvNFRfQ2ZSaGRTUW9HN0hLVm9kd0lSN2c3c1lya21xdUR6Z0tQdldOZDlCT0ZuS1hpb25vZThlbE5xeVpOaVJWUVAtdElYWldhR25xVXp1Qzlac1Y3ak8tV0xDaGstUDY0dWkxTTJQM2M0OUdFS05BQnFTRjJYXzdfT0JyaHdNMUx3dVFyWm5nTjQ?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPdGZRX1phekpKOXZoS3ppNHYzQkpIemt0NFNrNEVMMzQ4RUYyOHlNdS1BTTdaRDB2b0ZPUk94VUNMNmMyQzN0c01CdXBTR0g0azlFZnBseWQ1ZDd1a1RmOFFqelpWX2p2eG5EYUhLbnhLOVQ0SDJERWVETTRESVlnS21WaGZKaEYtT0xkeGRsUTNDUTdJaW9BQ19oNHRxamc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxObjB1VGl5Y0NGWWcyNEF4VlRsb2lyaHJ0ZWZDVEVDbnpxMzNrZjlNdVNDd2V1M0xLVEctcFBoZ216RjN0TjgyWHJycm4wQVVhR0N0RkNVYVRuUlR3RVdqWkEtXzdRNjBUUWtwUmdWaGxGVWtIOXRLSHB5c2QyMy1LRVpQSExfRUlTclNj?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQalh5RXhxVmN3cHhuMlh0a3lCYjVId1R4YWJCdGF1NGNFUWpEYU9SS3cxaGxxbktORU0tU29WN3RmOXVlbW1zNzQ2ckx5RTVyZEhkQnFfSHE2c3FZQmIzaDFkRFpHX1hvMnhDcUlQdXgtSkp1NmZQcWladFFQS1ZEQkxVQTFiSmVFdnE0?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeWdfcEpYVHZCQnFSM29Cd3RWX2ZGTzh2TXFZd3NHMlEyc09JclFLQjVyajNvY0lRa3ZNcGVMUGRaU241ZnZaZGxSWWxNZGFLWTM2U09JeF85SUY0eG04WTJvSmc3MjZlWC0wUk9KaTVLZjdsY05mUEcxdXNwYVJKNFZnSUtMa0dnN3BJ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeDFkb2F5UHVsLURGeUptTGNFTWRhbW5jWmxDOFJqWncweTItUDJFdkJybk9oMjB1czU4MVBDNmNPSFkzQVhxbFcwUUF0c0NranlEY0xTTl92WGVxSk9OQ2NEa0I2Wk5qbHRHeUpTZGQwV0hJQ1JleFVHNVZRQjFXQzhESHlmMkFmN19N?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQVWNxWTBLbTZjVEhZTzdLNTZJMWRqSlNIS3dldmtxWEhjSlhLVkJpUlROeWk5MXBDeFYzcmNiMFlxNjk4NkV0MEZvM3g5eG5xZkFRMmFhM1k2S3o5NkdHMzZFQUpOZG5xem5qbDY1VGhoam5FMXhBUnE4Y2QzVTl2cU9xYzNvTTFzTUhYV0lVVUtLLTJCTjd2RVR2UDdKdmpuNlczb0FIRlVpUm5ndWlR?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRzg2ak1pa2s4RmlmaWtKeGdpM3hKV3BJRUZGZEpGMnIydnltbFNMVnd2Mi1QT0NoTmY4Q1EyWnJNdnFYemtNTDMxQXk5aEFXcnhJR0xaUDh0b0I0SjYwdU9LN2lnLWQyT08yZHlqc3R0LVhydzR1dmpNZXhkR1FuaXBIcnNMaFB0U0xn?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxPb250MmVfR1k0V2loVjkzN3RWNm1lUGx6UmJaUGtLZ1dCdjVhd1Rya3ZndkxTMmV3OHM2dGJLR245MGxJNVE4YlkzNERlV3VfM21pZUM1T21BcEI1YndvZzJEZXIydkVQazFaWUhUYkp2cXFad1gzVk9LTm0zY2pDY1BCTUpCbkxPaDZlMXA0OXpTa0dUVHNPMGdodWd5ZldPQ1Jta0NzNDI5OG9yeWhLWkk2bjBxZW1PeWMtNW9PU0FLUEZzc2djRmlrTUM2Y0ZLLUNnYmtVQUY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
