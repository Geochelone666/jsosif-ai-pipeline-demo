# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-06**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-06**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-07T06:09:00.454157+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 4, 'ai': 16, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261206T054233Z-9efaec0f/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 1 exact duplicates; 21 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 155.4400 |
| Return 1D (%) | 0.8172 |
| Return 1W (%) | 6.3036 |
| Return 1M (%) | -2.6861 |
| Return YTD (%) | 18.5942 |
| Return 1Y (%) | 11.6250 |
| Annualized volatility (%) | 32.8126 |
| Beta vs SPY | 0.7762 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.5008 |
| Downside deviation (rf=0, %) | 23.3901 |
| Sortino (rf=0) | 0.7026 |
| Historical VaR 95% (1D, %) | 3.0531 |
| Historical ES 95% (1D, %) | 4.9389 |
| Correlation vs SPY | 0.3570 |
| Tracking error vs SPY (%) | 30.8354 |
| P/E (trailing) | 43.91 |
| P/B | 5.41 |
| EV/EBITDA | 14.10 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 16.49 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.15 |
| MA50 | 147.5348 |
| Close vs MA50 (%) | 5.3582 |
| MA200 | 134.9519 |
| Close vs MA200 (%) | 15.1818 |
| RSI (14, Wilder) | 55.5740 |
| MACD (12,26) | 0.5390 |
| MACD signal (9) | 0.8864 |
| MACD histogram | -0.3474 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 155.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8172 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.3036 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.6861 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.5942 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.6250 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.8126 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.3901 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7026 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0531 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9389 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3570 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8354 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7762 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5008 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.4936 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.1495 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 43.9096 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.5740 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3474 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.3582 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.1818 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Summary: Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOVmlVUnN6MThFd3RaWXF3Ym9qVlpOanl0aTF1YmtheHU1RGpjOVBSRVhhNUtvRmFyUTNHUktzNlNLSGp0MmpRQmwtTkJlcVB3U3BrQ2pOWGdjWGk2aWhSb2VXbU55WjZLRFpxMnhNMlp4MTFJN3ZxRGxFWnh1NjRZbkNWRS1iU0I5a1BxdHpMMlhMM0F1NDNTdXlRM1hZdw?oc=5>

### Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Summary: Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOSEl1a1p5NXVPVUlub3JfdThlaDFKN1hpTFM5MnpQMlR4T1pxb3hiQ0tiZ1dYQ0tya0xsanBkUlFmTDBiVENKdHVQc201dzlCWFVLZFhHMDFQSERqczNCWnBKWTdSZXJ4MVMtV1E3SWxjXy11cEM3Mm9fZEtHM3oyZmxBeUt5OWFXdFVXTnNGZHlJRk1QMEEzVWhTQlN6NTl4b1dfZlJOX3VpZzZMYWlpVQ?oc=5>

### Did New COO Appointment Just Shift Jacobs Solutions (J) Investment Narrative?
- Summary: Jacobs Solutions appoints new COO, potentially altering investor perception.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVHpSZllWWTFmZFdIUDg2aGtackpKWmo0bFZkNV93Zjl4VkpOTTVjNV9iemVTb214NDQ1aGJrREFjWjhBNEVWQkZjSUxjR0N0QXRMdEJCbm5DRWdqU0lmZ3lwWXQ5aXFIdXdYRjgxS3pXeG1Sd2dMVlpfY09waC0wSWN3TzJnQmNib1NLUlNkd3lBNXpwYTdqQUtsNA?oc=5>

### Jacobs Solutions (J) Stock Forecast and Price Target 2026 $J
- Summary: Analysts project 2026 price target for Jacobs Solutions shares.
- Date: 2026-12-04 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiX0FVX3lxTFBmTzJ4N00xU3lwTUV2dWRERWh4TXR4S3RLQkwwN21kN01lNVk4NDJYeVExaUFhVk5ZbWNNbFlkX1Via2puX1QxcHhLY3cybHRWa3VwSXNPNGNqdjVGc3Zv?oc=5>

### Can Jacobs' 135-Million-Gallon Project Reinforce Its Water Expertise?
- Summary: Jacobs plans a large water project to boost expertise.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOVk1OZHlVcXY0WXJuRkx0NzVrM3pLSlprTm4yeHVFbjBsdzUtQ2dXVV91X29TcVp1eElfcmdmSGtzRFNVZ2pQS19wR0NtQjhsUUEwY2RLeVlCOGRnQ0VBYW9hN3ZPUUMzLVpKQ2VpNjdXMkJVX2RhR3FWTGlIZFVoS2hrMzJSU0IwdnVRZ2JxZGNrMm0tN212aGtQdGJqeHlD?oc=5>

### Weekly Recap: Fiscal 2026 growth and analyst price-target increases
- Summary: Review of 2026 growth outlook and analyst price-target hikes.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOY2MteXBHcEJrcERFSHBVS1pReV93ajd3SUFMYUU4R0xaYmdGV2k5N2gwM01PQ3dXMVRyOWZVX2tDX3RHd3R5QXA0aGNtckJCalZWRjIxVXFJSXRSNE1LZVk2QnBhX1F3Tk9DMk5uSWtRTjZrcTZIRUp6UEF1NDRIUVVsMThocDF4a2tNZkpnV1FXX0FZZ2M5ZGdaNWRjaWxMa0ZWQXhfVU9TUUFMUDBJSWhhMVllLURZR3lGbXlma2l1QkRBS3Nj?oc=5>

### Plans call for a new wastewater system at a Danish plant serving about 200,000 people.
- Summary: Jacobs to build wastewater system for Danish plant.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPZEdnWEFDOG5kUVlmRzJzb2duWGRHalB0cFZiajZFT0NWeTBCT2xmSTBlNDhXa1o5QmRqUmxEOHJLWDdGVVlPU3RIR3drN2ltbEpyNDYwR1doQkdnWDhyczJLOWJQV0lGZ3U4Umc2WGYtZ25lUkdtWFhWSTY0WlE4NmpnakUxR2ZLTG81LUtLXzlzblJFNmFURDhXVmJINEo3VXVfbGx5UTZOT0JoT0pWbUZn?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Summary: Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5>

### Jacobs Stock (NYSE:J): Keating’s Share Sale and Quarterly Results Draw Attention
- Summary: Jacobs Stock (NYSE:J): Keating’s Share Sale and Quarterly Results Draw Attention
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQTVJFWHppLTI1ZFNlNlRXaXRncXkzcEgyQllxUTMzN01Vc2ZzYXZQRk5sNjI3R1A2WWM2SkNJY1BfbVFVeThYUXVad3FMMGh6dEIyMU1vanNaa2tVZXV6TUxoNDlpSEZGY2pvcnJxRFgxTGVBSFNqSkNhaEdoMFV2VW44NFdaQzlLNUNuQXlEcDBncWN1TjlQdXNYQVU4eGhEMmlYWkRhbE1JNUdMQ0xfSnNsMDQxOFNlM2RfMzZ3?oc=5>

### Jacobs Solutions (NYSE:J) Stock Forecast & Analyst Predictions
- Summary: Analysts provide stock forecasts for Jacobs Solutions.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5>

### Jacobs Solutions (NYSE:J) Stock Unloaded by Rep. William R. Keating
- Summary: Rep. Keating unloads J shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPNEtVTkhSWDRiYmRvNXZvb2QtWndnQWxSeW5oNEgzUUFDNXR2QXBoMnlGLTdMWmlFT0tqR3RjZ0VQaExLa09PSVZ2c2JZLVVDWldCUDB4amNJSmowWkZkMWR1dnNXTFl3bHNvdUVQVHZzcHZNRUU4Sld4eTYzSmhkWkFxUGRBMjFkU0tfRDU4dGdWZnNiMkZGbllhdThJVDdReVdJVmJkYV9Xc2dFclg1bmVrclNZNExuemdJZ254UWNWRUlV?oc=5>

### Jacobs Solutions (NYSE:J) Stock Rating Raised to Buy at Wall Street Zen
- Summary: Wall Street Zen upgrades Jacobs Solutions to Buy, boosting investor confidence.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNZFpJWjA4a0M5ZVYzUzVxUjF3bXpLVXR3eGxFaG41ZmQ3T1hRNHNKTkRBdzVYU01qYzI5M3RhdUJENHc1d0hPNjVhNV9teXNrWERaY2h5dVhHUWpQUFNkRGRhSXA0bDltNzVQcE15bE1BQlZlTnV5TlRZOXJDdlMwLUlpdklYR3FkY1lZYzBMVkIwUXZqT3pVcUU0VkRzUWE2Qzdwd21YX2ZZRzF0OXp4bGoybVFOazhvMm1OUWpJem5nMjJOTUMwTzlKVQ?oc=5>

### Stock grants of 6,660 and 13,321 units vest on different schedules for Jacobs Solutions (J) COO Mark Fallon.
- Summary: COO Mark Fallon’s stock units vesting on staggered dates, reflecting ongoing equity compensation.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPOWpUR0NGdjZXM1ZvR0djR05VRzVtNXNzS1FjZ3VJVTVDVHRfZ2NfTkxlaWY0YURJQXJPbS1pZEpvNExpRnV5MHVkUzEyeVBKVmFGSml1TDBqdk8zbkdsb1JJRUJJTy1EWXBNLVBMUGptVkM3SURldm94V1piNi1kbDVYNFhYQncxeFZWd2UxQ2M5NVhrUF9XejdQLURST1hXU2tKSXRBakxoQXd2RUQySQ?oc=5>

### JACOBS SOLUTIONS INC. Initial Statement of Beneficial Ownership
- Summary: Jacobs Solutions files initial beneficial ownership statement, disclosing share ownership details.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNRXZYRHgzTEpab0I4NHlmR1FpZjJwU08xMFFpaEVTaVRkUF80eGtxR0hfeUE4R3lRU0RLQWpkS1AxbVVfVHl3N0MzMnRqNlBFRWQ5aUxCaFkzMWhzc194RVhUXzFtV0MyVEs4TlNwWWZXTmU5bW5sTW5iQVVMRTRla1FwSmozaGJweWV0ZFdQTTdVaWlBTzZCRDZ0WHhsanB2Q004NE8xdkJubzlPSXExVmE1M0phb1RJLXFUUlhqcVgxOWpleWJR?oc=5>

### When his stock units vested, Jacobs Solutions (J) CEO Pragada tendered 955 shares for tax withholding.
- Summary: CEO Pragada’s vested stock units led to 955 shares tendered for tax purposes.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQVkRhYXdqYjhtWldId3JLQU94ZEV3V2lJLUZjN19mck9hSHRVbU1rS1loUExWalpEUXhCZUc0Nm44S3kwQnk5RVBqQ2V3SFZYUk1HSVRRaHBwVnVNTnRSZkJjcWJWM2dVTWVWLWQzdkVVNVFJX1NfVXl2eUI2UWVQUjVvaFVZckxFX25OYUdiclZlVTQ5WV9KT3ZRYWZkMzFiOUhxVk9JTVFSRkg1VmtRVA?oc=5>

### As his stock units vested, Jacobs Solutions (J) executive VP Allen tendered 112 shares for taxes.
- Summary: Executive VP Allen’s vested units prompted 112 shares tendered for tax withholding.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPbm51MG5LT2x5dVNmN3JzekFabjFUNVA0Sndxd3h3UTBqSGVwTzhhbjV2b0JudmgteWxPR2NiSTdMeXN4a2FjUVJwUVZ5M0FTbW53c0pNZnV1eTNZSDh1RWM4alJIVVF5QlZoZVlHd0pub0NEZ0tPTXA4MW11QVpWd3V3Y1dHQm94d29kdlloYXl0TE4xT3hrZGNjS1RIWGhIVDZTZUJXbkhLUXRYYXkzTw?oc=5>

### When his stock units vested, Jacobs Solutions (J) CFO Nathamuni had 402 shares withheld for taxes.
- Summary: CFO Nathamuni’s vested units resulted in 402 shares withheld for taxes.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQdTZWa1BIdWhLcW8tbEdDcFBoLXRnWTc1VnhhY1pjM3ozMWY0ZlMxYmFrT3ViQ1ZVTHBJMjVBOXNJbktydjFrZURQLXpnUUVWLXZXTUFQcjZob2hxU0dpU1VUeFc4bjh5cXN3TExDcERGNGQwbVctTUQxaGNvVS1yU2hnYWgxc3loQWM1cFl1WjdhNVlhZVpGVXRmNGVacndjb21SQVlXaWMzOU8yc0JjaQ?oc=5>

### Wrapped Jacobs Solutions Tokenized Stock (xStock): Funding, Investors, Team and Key Events
- Summary: Jacobs Solutions launched tokenized stock, offering new investment avenues and highlighting key team members.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5>

### Patrick Hill is set to take leave in March 2027 as APTIM's former CEO joins Jacobs as COO.
- Summary: Jacobs Solutions hires former APTIM CEO as COO, strengthening leadership team.
- Date: 2026-12-01 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPUjVFWFhNYUpMQXpDUkJxc3pfMUx6ZjRiTHZMUjJqOHJ4UWIxX0xZUEdaOXdLR2dLdXhKQ08zdHVNd001blpGRktsTlBhOEctRF9NcjBra2EtTm9iSUxjcld0SGhSUWUwZUJpb05wNXUtSm1lLUJ2TTI0bk9NZE9zcG1mWjZYb1NBN1pjM25mY3o5bjVsai1WYUQ3YWlJdndILWg0YjBrR2FrVGdoQTAzREZB?oc=5>

### Jacobs Solutions CFO Venkatesh Nathamuni Withholds 402 Shares for RSU Tax Obligations
- Summary: CFO Nathamuni withheld 402 shares to meet RSU tax obligations.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPZkVneF9zbkxZQ3RsZWlVTjc1RFdXZVhKclc2b25yWDFzOHlVeEloWlFLcWVFLXpscmFXSnZqcmRFclcwRWhLa2Nfb1ZSb0tHYUd0SVIzYlUzd0hYSlRraWtKY2YzaGVzaTFqcFZEWEtvaUNnUG9DVzJyMkNUeUdHT1pQTF9Hc3BYV3AxbktpbEhxUHRSbmxHd0ZNRVh4aTBhV2FJdVlhMGQ5S3U1N2x3VG5vcC0tdWUtS3gybVJ1b1FzMHgteFA2TUVad0Y?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **43.91** | **5.41** | **14.10** | **49.40** | **18,054,627,328.00 USD** | **11.63** |
| ACM | 30.33 | 4.83 | 13.98 | -7.10 | 11,095,698,432.00 USD | -16.73 |
| FLR | N/A | 2.64 | 12.12 | 10.50 | 6,704,036,352.00 USD | 15.07 |
| KBR | 10.99 | 2.70 | 10.22 | 5.00 | 4,766,919,680.00 USD | -13.74 |

Peers fetched as_of: 2026-12-06; J reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-06

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-23
- Revenue (latest available single quarter): 4,142,644,000.00 USD; period 2018-06-30/2018-09-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 136,553,000.00 USD; period 2026-03-28/2026-06-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/52988/000162828026075495/jec-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxOVmlVUnN6MThFd3RaWXF3Ym9qVlpOanl0aTF1YmtheHU1RGpjOVBSRVhhNUtvRmFyUTNHUktzNlNLSGp0MmpRQmwtTkJlcVB3U3BrQ2pOWGdjWGk2aWhSb2VXbU55WjZLRFpxMnhNMlp4MTFJN3ZxRGxFWnh1NjRZbkNWRS1iU0I5a1BxdHpMMlhMM0F1NDNTdXlRM1hZdw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOSEl1a1p5NXVPVUlub3JfdThlaDFKN1hpTFM5MnpQMlR4T1pxb3hiQ0tiZ1dYQ0tya0xsanBkUlFmTDBiVENKdHVQc201dzlCWFVLZFhHMDFQSERqczNCWnBKWTdSZXJ4MVMtV1E3SWxjXy11cEM3Mm9fZEtHM3oyZmxBeUt5OWFXdFVXTnNGZHlJRk1QMEEzVWhTQlN6NTl4b1dfZlJOX3VpZzZMYWlpVQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVHpSZllWWTFmZFdIUDg2aGtackpKWmo0bFZkNV93Zjl4VkpOTTVjNV9iemVTb214NDQ1aGJrREFjWjhBNEVWQkZjSUxjR0N0QXRMdEJCbm5DRWdqU0lmZ3lwWXQ5aXFIdXdYRjgxS3pXeG1Sd2dMVlpfY09waC0wSWN3TzJnQmNib1NLUlNkd3lBNXpwYTdqQUtsNA?oc=5
- https://news.google.com/rss/articles/CBMiX0FVX3lxTFBmTzJ4N00xU3lwTUV2dWRERWh4TXR4S3RLQkwwN21kN01lNVk4NDJYeVExaUFhVk5ZbWNNbFlkX1Via2puX1QxcHhLY3cybHRWa3VwSXNPNGNqdjVGc3Zv?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOVk1OZHlVcXY0WXJuRkx0NzVrM3pLSlprTm4yeHVFbjBsdzUtQ2dXVV91X29TcVp1eElfcmdmSGtzRFNVZ2pQS19wR0NtQjhsUUEwY2RLeVlCOGRnQ0VBYW9hN3ZPUUMzLVpKQ2VpNjdXMkJVX2RhR3FWTGlIZFVoS2hrMzJSU0IwdnVRZ2JxZGNrMm0tN212aGtQdGJqeHlD?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPRHpvSVBrbXNSMUFnOGM0OFNQUnhUWS02X1RyajlTbkRhZmwzMklkNjF3WXNlVk9RTmRic2JrMEp4WHoyaWF0c1Q0R2EwbkZYbFpSeXd5UkhJcV93SzhlWVhkWXctZWhROUhoUjNxUGFFeWFGcENkS3Exc0ZvcFQwZmo4QnREMXZrS2pZb0UzUTgzV1ItQWtBVjNfUEJKdHM?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOY2MteXBHcEJrcERFSHBVS1pReV93ajd3SUFMYUU4R0xaYmdGV2k5N2gwM01PQ3dXMVRyOWZVX2tDX3RHd3R5QXA0aGNtckJCalZWRjIxVXFJSXRSNE1LZVk2QnBhX1F3Tk9DMk5uSWtRTjZrcTZIRUp6UEF1NDRIUVVsMThocDF4a2tNZkpnV1FXX0FZZ2M5ZGdaNWRjaWxMa0ZWQXhfVU9TUUFMUDBJSWhhMVllLURZR3lGbXlma2l1QkRBS3Nj?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPZEdnWEFDOG5kUVlmRzJzb2duWGRHalB0cFZiajZFT0NWeTBCT2xmSTBlNDhXa1o5QmRqUmxEOHJLWDdGVVlPU3RIR3drN2ltbEpyNDYwR1doQkdnWDhyczJLOWJQV0lGZ3U4Umc2WGYtZ25lUkdtWFhWSTY0WlE4NmpnakUxR2ZLTG81LUtLXzlzblJFNmFURDhXVmJINEo3VXVfbGx5UTZOT0JoT0pWbUZn?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQTVJFWHppLTI1ZFNlNlRXaXRncXkzcEgyQllxUTMzN01Vc2ZzYXZQRk5sNjI3R1A2WWM2SkNJY1BfbVFVeThYUXVad3FMMGh6dEIyMU1vanNaa2tVZXV6TUxoNDlpSEZGY2pvcnJxRFgxTGVBSFNqSkNhaEdoMFV2VW44NFdaQzlLNUNuQXlEcDBncWN1TjlQdXNYQVU4eGhEMmlYWkRhbE1JNUdMQ0xfSnNsMDQxOFNlM2RfMzZ3?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPNEtVTkhSWDRiYmRvNXZvb2QtWndnQWxSeW5oNEgzUUFDNXR2QXBoMnlGLTdMWmlFT0tqR3RjZ0VQaExLa09PSVZ2c2JZLVVDWldCUDB4amNJSmowWkZkMWR1dnNXTFl3bHNvdUVQVHZzcHZNRUU4Sld4eTYzSmhkWkFxUGRBMjFkU0tfRDU4dGdWZnNiMkZGbllhdThJVDdReVdJVmJkYV9Xc2dFclg1bmVrclNZNExuemdJZ254UWNWRUlV?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNZFpJWjA4a0M5ZVYzUzVxUjF3bXpLVXR3eGxFaG41ZmQ3T1hRNHNKTkRBdzVYU01qYzI5M3RhdUJENHc1d0hPNjVhNV9teXNrWERaY2h5dVhHUWpQUFNkRGRhSXA0bDltNzVQcE15bE1BQlZlTnV5TlRZOXJDdlMwLUlpdklYR3FkY1lZYzBMVkIwUXZqT3pVcUU0VkRzUWE2Qzdwd21YX2ZZRzF0OXp4bGoybVFOazhvMm1OUWpJem5nMjJOTUMwTzlKVQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPOWpUR0NGdjZXM1ZvR0djR05VRzVtNXNzS1FjZ3VJVTVDVHRfZ2NfTkxlaWY0YURJQXJPbS1pZEpvNExpRnV5MHVkUzEyeVBKVmFGSml1TDBqdk8zbkdsb1JJRUJJTy1EWXBNLVBMUGptVkM3SURldm94V1piNi1kbDVYNFhYQncxeFZWd2UxQ2M5NVhrUF9XejdQLURST1hXU2tKSXRBakxoQXd2RUQySQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNRXZYRHgzTEpab0I4NHlmR1FpZjJwU08xMFFpaEVTaVRkUF80eGtxR0hfeUE4R3lRU0RLQWpkS1AxbVVfVHl3N0MzMnRqNlBFRWQ5aUxCaFkzMWhzc194RVhUXzFtV0MyVEs4TlNwWWZXTmU5bW5sTW5iQVVMRTRla1FwSmozaGJweWV0ZFdQTTdVaWlBTzZCRDZ0WHhsanB2Q004NE8xdkJubzlPSXExVmE1M0phb1RJLXFUUlhqcVgxOWpleWJR?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQVkRhYXdqYjhtWldId3JLQU94ZEV3V2lJLUZjN19mck9hSHRVbU1rS1loUExWalpEUXhCZUc0Nm44S3kwQnk5RVBqQ2V3SFZYUk1HSVRRaHBwVnVNTnRSZkJjcWJWM2dVTWVWLWQzdkVVNVFJX1NfVXl2eUI2UWVQUjVvaFVZckxFX25OYUdiclZlVTQ5WV9KT3ZRYWZkMzFiOUhxVk9JTVFSRkg1VmtRVA?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPbm51MG5LT2x5dVNmN3JzekFabjFUNVA0Sndxd3h3UTBqSGVwTzhhbjV2b0JudmgteWxPR2NiSTdMeXN4a2FjUVJwUVZ5M0FTbW53c0pNZnV1eTNZSDh1RWM4alJIVVF5QlZoZVlHd0pub0NEZ0tPTXA4MW11QVpWd3V3Y1dHQm94d29kdlloYXl0TE4xT3hrZGNjS1RIWGhIVDZTZUJXbkhLUXRYYXkzTw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQdTZWa1BIdWhLcW8tbEdDcFBoLXRnWTc1VnhhY1pjM3ozMWY0ZlMxYmFrT3ViQ1ZVTHBJMjVBOXNJbktydjFrZURQLXpnUUVWLXZXTUFQcjZob2hxU0dpU1VUeFc4bjh5cXN3TExDcERGNGQwbVctTUQxaGNvVS1yU2hnYWgxc3loQWM1cFl1WjdhNVlhZVpGVXRmNGVacndjb21SQVlXaWMzOU8yc0JjaQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPUjVFWFhNYUpMQXpDUkJxc3pfMUx6ZjRiTHZMUjJqOHJ4UWIxX0xZUEdaOXdLR2dLdXhKQ08zdHVNd001blpGRktsTlBhOEctRF9NcjBra2EtTm9iSUxjcld0SGhSUWUwZUJpb05wNXUtSm1lLUJ2TTI0bk9NZE9zcG1mWjZYb1NBN1pjM25mY3o5bjVsai1WYUQ3YWlJdndILWg0YjBrR2FrVGdoQTAzREZB?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPZkVneF9zbkxZQ3RsZWlVTjc1RFdXZVhKclc2b25yWDFzOHlVeEloWlFLcWVFLXpscmFXSnZqcmRFclcwRWhLa2Nfb1ZSb0tHYUd0SVIzYlUzd0hYSlRraWtKY2YzaGVzaTFqcFZEWEtvaUNnUG9DVzJyMkNUeUdHT1pQTF9Hc3BYV3AxbktpbEhxUHRSbmxHd0ZNRVh4aTBhV2FJdVlhMGQ5S3U1N2x3VG5vcC0tdWUtS3gybVJ1b1FzMHgteFA2TUVad0Y?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
