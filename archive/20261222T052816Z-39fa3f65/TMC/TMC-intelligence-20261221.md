# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:46:04.531407+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 18, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 17 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.0100 |
| Return 1D (%) | -7.7982 |
| Return 1W (%) | 8.6486 |
| Return 1M (%) | 32.2368 |
| Return YTD (%) | -67.4230 |
| Return 1Y (%) | -74.5247 |
| Annualized volatility (%) | 95.1974 |
| Beta vs SPY | 3.1361 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.9527 |
| Downside deviation (rf=0, %) | 64.9165 |
| Sortino (rf=0) | -1.3971 |
| Historical VaR 95% (1D, %) | 8.7111 |
| Historical ES 95% (1D, %) | 11.7324 |
| Correlation vs SPY | 0.5222 |
| Tracking error vs SPY (%) | 87.9639 |
| P/E (trailing) | N/A |
| P/B | -20.30 |
| EV/EBITDA | -4.41 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.44 |
| MA50 | 2.2600 |
| Close vs MA50 (%) | -11.0619 |
| MA200 | 4.0835 |
| Close vs MA200 (%) | -50.7778 |
| RSI (14, Wilder) | 46.8444 |
| MACD (12,26) | -0.0921 |
| MACD signal (9) | -0.1106 |
| MACD histogram | 0.0185 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -7.7982 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.6486 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 32.2368 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -67.4230 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -74.5247 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 95.1974 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.9165 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3971 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.7111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.7324 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5222 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 87.9639 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.1361 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9527 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4414 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.8444 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0185 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -11.0619 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -50.7778 -> Clearly below the moving-average trend level.

## TAILWINDS

### TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Summary: TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5>

### The Metals Company Jumps 16% as Mining Shares Rally
- Summary: The Metals Company Jumps 16% as Mining Shares Rally
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNQTBJU0FDN3Q4T1dLTUJkSHRVU001OU5iNFpvelNpSURoZDBadVpkaGdzNFU1aGVRaHFaNFh2MGt2YkxEZGQ5SkxGYV9ZT2o1dHpXTnAyYWdteHp0b3N3TW5pRXFfYzZoZTc2eUdKdGJUTjBPSlkzWUZEMUVzR1dSVE9WMW8?oc=5>

### TMC the metals company Inc. Announces NOAA Certification of USA-A Deep-Sea Nodule Application
- Summary: TMC receives NOAA certification for its USA‑A deep‑sea nodule application, supporting future exploration and extraction.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5>

### TMC the metals company gets NOAA certification for its USA‑A nodule application
- Summary: TMC secures NOAA certification for its USA‑A nodule application, enabling deeper ocean resource development.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTEFZQ3pkaVdPaFo2QmpIcWtERGx3MzJEXzhUaF82bWV2WnBTUGRSUHhMOHdjam90Xzl2M2p6dFRLMkpINEI1UTYxMWM3R2hkVW43OHNyNXBJT09CMW1IWUlTSV90X0JGS0t1cjhRZ01URzBnX2ZRNjZ0NXQ2YldRdEFHRGlsM2NIWV9B?oc=5>

### TMC jumps after NOAA certified its deep-sea permit application (TMC:NASDAQ)
- Summary: TMC's stock rises after NOAA certifies its deep-sea permit, signaling regulatory approval for mining operations.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5>

### The Metals Royalty Company Congratulates TMC on NOAA Certification of the First Application for a Commercial Deep-Sea Nodule Recovery Permit Under U.S. Law
- Summary: TMC receives NOAA certification for first commercial deep-sea nodule recovery permit, marking a regulatory milestone and opening new exploration opportunities.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5>

### Industry First: NOAA Certifies TMC USA’s Consolidated Application for a Commercial Deep-Sea Nodule Recovery Permit and an Exploration License
- Summary: NOAA approved TMC USA's permit for deep-sea nodule recovery, enabling commercial operations.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNZ0FCQ3hUbDktOXVjQjZaWnd6Y2k3TG9HMndNQmU2YmdFVU5id0JPa0NMSjBmaDJIX0NKVTN4Ul81dlpDYW5jTHhINjFVOHBMQ0lhdkozTWt1dVZNLUFhZEhKS01vRTAtQmtuQmliT1BhcXpBaXpaanljNVkycU1EajNhR01aMFZxdFE2WnktQ29nU21j?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC Is One Step Closer to Deep-Sea Mining—What Could It Mean for the Stock?
- Summary: Progress toward deep‑sea mining signals potential revenue growth and operational expansion.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOeE9jU0pDYXVoc0FMVUFHRE50WUFQQ2lWZDU2TVViQThuRGY3WlFrdnVlSFUzaWhCYm54X242LVdrTEFDeUxQTDB3THhmdktXamlVWmhuemNOM1VpZUZjOU9reWhkQmh1RWZ3cTRHUWltejZjdWVndUpFLXhhcmtiVXVkUjZlSGpKc21mdk9oQ1RGQTg?oc=5>

### TMC Metals Moves Closer To Deep-Sea Mining After Major NOAA Milestone
- Summary: Further NOAA approval advances TMC’s deep‑sea mining project timeline.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5>

### TMC the metals company says NOAA certifies its consolidated USA-A deep-sea application
- Summary: NOAA certifies TMC’s consolidated USA-A deep‑sea application, enabling commercial nodule recovery under U.S. law.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5>

### TMC the metals company Inc. Published Year-End Letter to Shareholders Entitled Miles Below the Tape
- Summary: Year‑end shareholder letter outlining future outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbXRwb0dHTUs2ek1LZWxMeElWcWotckFDMUZicTFDS1dGT3BQXzBmNGt0ZFdOUkwzM0FQbmlSOFUyN3FFLWY3NlJOakdCZ29lQUZiejhvLWpmY3R0NkFXa3lfM3NsYnF3LUpCM0hOQURDeWtaOGN1SFRlR2dmTnVEeGY2RERYRjU3aXZrVmo5eDNiSXFUcDRTZ1g5M040WlQ3RlJNVnEtcWlzVElJSUVJdVJ5TTMxb0lFOUhZ?oc=5>

### TMC the Metals Company CEO Sets Out Deep-Sea Mining Strategy and Cost Targets
- Summary: CEO announces deep‑sea mining strategy and cost goals.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOQTZEOEpJNXBaUEwtU2UzRzJPTnY3eVl6VWtSb3N3OTJ3UXhTUWFJU09jMmV3ZlZBa1RMR3R0QlNfMUxDN1lIc2Q3ZmRDYnhxdjlxNnNJWjc5dWVOZlhTS3VzM0l3Z3M2UEI4amtnSXNVdjl5Q3hrWUhIdG50VzV0NE9pZERCdk1RLWxkTjJaYWN4eVVYMjlXNkRLZmY3eUYwbzl6ZUNUVk8xYmtFcUZ4Z3JJbXJTNTB0N3RuVzRKLUdrQm80ZEpwa0N4NER3LWNWdnRFeFR3?oc=5>

### TMC the metals Co publishes year-end shareholder letter on company website
- Summary: Year‑end shareholder letter released on website.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQUVE2M3VVYzF4VlRuNWNQUGRLcGZZeUo3XzRjN0VwNzRVU3FIb0d0NlFsVU1qU1JDZHBaRzJZMkFiOEk5WXpNRkk5Vm5NQ2FLR1hxRTNMSmZUNlN4VGswT2tzUnRQUjhRU19Uc2Z2TS1xRVJNajNZaFVoRV9BSG9zR0JTZllJSF9DNzd4ZEdXUG5GbkN0YlVxeUdDYmUwZkFaM1J6X1RralNub1dyb2M0ZzFYbmFkdHg1dWhmaWh4aUxOY1NMbG9qM3FBckJKYXc?oc=5>

### TMC Stock: An Insider Bought $1.9 Million Under $2 a Share
- Summary: Insider purchase of $1.9M shares below $2 each.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5>

### TMC: TMC the metals company Inc. filed SEC Form 8-K: Regulation FD Disclosure, Financial Statements and Exhibits
- Summary: TMC filed a Regulation FD disclosure with financial statements and exhibits, providing updated company information.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNdFE5bzhEVlBnU2Z3YmN3SzFNMmdNOTRsY2Rlc3BmNGJ5aTBBLXlUQ1RWOUFULXA0N2NyOFBDd1BrOHlTMmotR3VCek9Nbi1WZ1dSY0ViSG83clpYSHU1WGdjQTctVU5NVDJjbmItWm1CcWhfTFNNQnViTk5sOGRnZjEyRjVQS2JJSlp3QUJoQ19kRXpnSmpqeGFZMHkzNnRT?oc=5>

### TMC Publishes Year-End Shareholder Letter Highlighting Strategic Resource Importance
- Summary: TMC releases a shareholder letter emphasizing the importance of its strategic resources.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAJBVV95cUxPRjdudHVsajRmSGlMeTI3WWYtOWZpSnM5UkJMakdHeUxZVVRUS3Q3emYyRThGUVpPa05TTjZMeFlrV0RaZ2VaNnJvSkJ3TVI0RFBYaDNnd0ItUmQ5SkhUcGI2SGYza1ZhU3FnSEtSTUVmU2ZBYW96Ui1vT1d6dWxjdjRtNk9VRkh6Rm1mTW94UG1zbEVZMlhHRGF4WGRTdVVrNjJjdVFUWDd5TFNjUUZ1a0doazUxMWNsTFdsUjFXbDhOeDB0Y1VaMVk5SjczbUJSYzR2dE15S19JcUFSRVcyUGstVkdiYm50RU4zTmhfYTlLSkRzRE1PYlB1YUFESVVvdF80UFpfdzhscFFrOHNNLV9jYzAzcXoy?oc=5>

### Form 8K TMC the metals Co Inc. For: 21 December By Investing.com
- Summary: TMC filed a Form 8-K on December 21, detailing corporate updates and disclosures.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPNWxDMWIzTlE0dDd6X3ltVmRnbGlJR3JrREhRZmtCU3lyMl9YN3gzWTFlNXdoQmpBcUJSbGZnMjVUM2tNem1xeDdtcXJpVFBySEhyaWp3cnN0TmxwZHF3U1BCWXpDWGh6SHowdHZULUczNThVNXVUTFkwMTNobm55Y295T0RsTkNSNDhZRnJfWEtmaWkyMUNjUml3bkVKVVlFZ1lJWEVEbmRMQQ?oc=5>

## RISKS

### TMC the metals company (NASDAQ:TMC) Penny Stock Trading Down 6% Today After NOAA Certification Rally
- Summary: TMC shares fell 6% after a NOAA certification rally, indicating a short-term market decline.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxORGVaZWk3NDBUSFVVMXhyc0NJTE9MaU5VNnVTTVVkbWpucFo1UUxmVWtUQ0s5VFYyalRwQzZjRmU1d01aTEw5X0tNZkw1aVpXaVo2TENydDNjcG05NFRVMjR6VlRyemdRSEowck5tSFYyZ25PMmQ0LXBEcWN6c0JURWJWOUxfT2pILXN1ZDVJZm5hTkdIU3c4eGJLeTF5TExvRUlmS0JsYnVfa0I2cDhOblJVUXZoY3JuWm1OWWdVN1J3X2RDMk5Z?oc=5>

### The Metals Company Edges Up 0% After Early Fade
- Summary: TMC stock remained flat after an early market fade, showing no significant movement.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNWnBvZ1FZUmtkcGt2VF9ZMHMzelRMaWVSZVQxQllpVWdoMDFvanlvU3pTRHFXMHBHVU5STEtvc2k5bll6RXBObV9jekVGLTdpZXk4cG1tdU1Za3h3b0hLTDlUeG9STjJxVUliWEJkUXFMaTNYbi1Zc3F3X1dSal9YZTFTalM?oc=5>

### Form 4 TMC the metals Co Inc.: Michael Bernard Hess (Director) For: 16 December
- Summary: Director Michael Bernard Hess files Form 4 indicating a change in ownership stakes.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxNckpOaU45R2lYZGVpa2FNX0xBcEFCNDdfTFNZUHhYRlJRdHZJWGV3TTYyVjhXMHJ6c3gyN1dfVmdQMEdWdGtON3JjdmdNOTZQalRzZURKZEZraVBQaTBXUktlU1JEUlRtaG4zRy1rNXF5SlpJVHpZemJ4UEF1MTVLdGc4aUZkX1BFVVctNzFOa3dtNjdCT04wVDlJcVpaeHdDUFVWWG1LM2pUVlVRUVVSNHVFazUwU043OGNwTzE4T2hSSUd6d0h1elpfXzZJOU14?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-20.30** | **-4.41** | **N/A** | **1,137,645,824.00 USD** | **-74.52** |
| MP | N/A | 3.27 | 103.44 | 190.90 | 6,387,341,824.00 USD | -33.61 |
| LAC | 3.40 | 0.29 | -21.41 | N/A | 449,028,384.00 USD | -74.95 |
| VALE | 61.31 | 1.08 | 1.86 | -3.90 | 41,749,045,248.00 USD | -20.68 |

Peers fetched as_of: 2026-12-21; TMC reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNQTBJU0FDN3Q4T1dLTUJkSHRVU001OU5iNFpvelNpSURoZDBadVpkaGdzNFU1aGVRaHFaNFh2MGt2YkxEZGQ5SkxGYV9ZT2o1dHpXTnAyYWdteHp0b3N3TW5pRXFfYzZoZTc2eUdKdGJUTjBPSlkzWUZEMUVzR1dSVE9WMW8?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTEFZQ3pkaVdPaFo2QmpIcWtERGx3MzJEXzhUaF82bWV2WnBTUGRSUHhMOHdjam90Xzl2M2p6dFRLMkpINEI1UTYxMWM3R2hkVW43OHNyNXBJT09CMW1IWUlTSV90X0JGS0t1cjhRZ01URzBnX2ZRNjZ0NXQ2YldRdEFHRGlsM2NIWV9B?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNZ0FCQ3hUbDktOXVjQjZaWnd6Y2k3TG9HMndNQmU2YmdFVU5id0JPa0NMSjBmaDJIX0NKVTN4Ul81dlpDYW5jTHhINjFVOHBMQ0lhdkozTWt1dVZNLUFhZEhKS01vRTAtQmtuQmliT1BhcXpBaXpaanljNVkycU1EajNhR01aMFZxdFE2WnktQ29nU21j?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOeE9jU0pDYXVoc0FMVUFHRE50WUFQQ2lWZDU2TVViQThuRGY3WlFrdnVlSFUzaWhCYm54X242LVdrTEFDeUxQTDB3THhmdktXamlVWmhuemNOM1VpZUZjOU9reWhkQmh1RWZ3cTRHUWltejZjdWVndUpFLXhhcmtiVXVkUjZlSGpKc21mdk9oQ1RGQTg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbXRwb0dHTUs2ek1LZWxMeElWcWotckFDMUZicTFDS1dGT3BQXzBmNGt0ZFdOUkwzM0FQbmlSOFUyN3FFLWY3NlJOakdCZ29lQUZiejhvLWpmY3R0NkFXa3lfM3NsYnF3LUpCM0hOQURDeWtaOGN1SFRlR2dmTnVEeGY2RERYRjU3aXZrVmo5eDNiSXFUcDRTZ1g5M040WlQ3RlJNVnEtcWlzVElJSUVJdVJ5TTMxb0lFOUhZ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOQTZEOEpJNXBaUEwtU2UzRzJPTnY3eVl6VWtSb3N3OTJ3UXhTUWFJU09jMmV3ZlZBa1RMR3R0QlNfMUxDN1lIc2Q3ZmRDYnhxdjlxNnNJWjc5dWVOZlhTS3VzM0l3Z3M2UEI4amtnSXNVdjl5Q3hrWUhIdG50VzV0NE9pZERCdk1RLWxkTjJaYWN4eVVYMjlXNkRLZmY3eUYwbzl6ZUNUVk8xYmtFcUZ4Z3JJbXJTNTB0N3RuVzRKLUdrQm80ZEpwa0N4NER3LWNWdnRFeFR3?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQUVE2M3VVYzF4VlRuNWNQUGRLcGZZeUo3XzRjN0VwNzRVU3FIb0d0NlFsVU1qU1JDZHBaRzJZMkFiOEk5WXpNRkk5Vm5NQ2FLR1hxRTNMSmZUNlN4VGswT2tzUnRQUjhRU19Uc2Z2TS1xRVJNajNZaFVoRV9BSG9zR0JTZllJSF9DNzd4ZEdXUG5GbkN0YlVxeUdDYmUwZkFaM1J6X1RralNub1dyb2M0ZzFYbmFkdHg1dWhmaWh4aUxOY1NMbG9qM3FBckJKYXc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNdVl2d3J3c3RnTjF5bWpRakFJamRwOEZQV1VNbkxtcUxpN0lnTmZjZnVwV1hWYzRYSXhyeGc0LTVtajZTanZFS2RkWUdtS2dlUTh1SUllUnVTNzJKbkJHYXpWRDZRdWdWYjZMMldrM2kyTWJXUHZFaDMwRHFRMHpNU0VBRzZfQkdmbWlkcENjZkhmVzhCX0E?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNdFE5bzhEVlBnU2Z3YmN3SzFNMmdNOTRsY2Rlc3BmNGJ5aTBBLXlUQ1RWOUFULXA0N2NyOFBDd1BrOHlTMmotR3VCek9Nbi1WZ1dSY0ViSG83clpYSHU1WGdjQTctVU5NVDJjbmItWm1CcWhfTFNNQnViTk5sOGRnZjEyRjVQS2JJSlp3QUJoQ19kRXpnSmpqeGFZMHkzNnRT?oc=5
- https://news.google.com/rss/articles/CBMimAJBVV95cUxPRjdudHVsajRmSGlMeTI3WWYtOWZpSnM5UkJMakdHeUxZVVRUS3Q3emYyRThGUVpPa05TTjZMeFlrV0RaZ2VaNnJvSkJ3TVI0RFBYaDNnd0ItUmQ5SkhUcGI2SGYza1ZhU3FnSEtSTUVmU2ZBYW96Ui1vT1d6dWxjdjRtNk9VRkh6Rm1mTW94UG1zbEVZMlhHRGF4WGRTdVVrNjJjdVFUWDd5TFNjUUZ1a0doazUxMWNsTFdsUjFXbDhOeDB0Y1VaMVk5SjczbUJSYzR2dE15S19JcUFSRVcyUGstVkdiYm50RU4zTmhfYTlLSkRzRE1PYlB1YUFESVVvdF80UFpfdzhscFFrOHNNLV9jYzAzcXoy?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPNWxDMWIzTlE0dDd6X3ltVmRnbGlJR3JrREhRZmtCU3lyMl9YN3gzWTFlNXdoQmpBcUJSbGZnMjVUM2tNem1xeDdtcXJpVFBySEhyaWp3cnN0TmxwZHF3U1BCWXpDWGh6SHowdHZULUczNThVNXVUTFkwMTNobm55Y295T0RsTkNSNDhZRnJfWEtmaWkyMUNjUml3bkVKVVlFZ1lJWEVEbmRMQQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxORGVaZWk3NDBUSFVVMXhyc0NJTE9MaU5VNnVTTVVkbWpucFo1UUxmVWtUQ0s5VFYyalRwQzZjRmU1d01aTEw5X0tNZkw1aVpXaVo2TENydDNjcG05NFRVMjR6VlRyemdRSEowck5tSFYyZ25PMmQ0LXBEcWN6c0JURWJWOUxfT2pILXN1ZDVJZm5hTkdIU3c4eGJLeTF5TExvRUlmS0JsYnVfa0I2cDhOblJVUXZoY3JuWm1OWWdVN1J3X2RDMk5Z?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNWnBvZ1FZUmtkcGt2VF9ZMHMzelRMaWVSZVQxQllpVWdoMDFvanlvU3pTRHFXMHBHVU5STEtvc2k5bll6RXBObV9jekVGLTdpZXk4cG1tdU1Za3h3b0hLTDlUeG9STjJxVUliWEJkUXFMaTNYbi1Zc3F3X1dSal9YZTFTalM?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNckpOaU45R2lYZGVpa2FNX0xBcEFCNDdfTFNZUHhYRlJRdHZJWGV3TTYyVjhXMHJ6c3gyN1dfVmdQMEdWdGtON3JjdmdNOTZQalRzZURKZEZraVBQaTBXUktlU1JEUlRtaG4zRy1rNXF5SlpJVHpZemJ4UEF1MTVLdGc4aUZkX1BFVVctNzFOa3dtNjdCT04wVDlJcVpaeHdDUFVWWG1LM2pUVlVRUVVSNHVFazUwU043OGNwTzE4T2hSSUd6d0h1elpfXzZJOU14?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
