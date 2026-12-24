# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-22**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:53:51.833268+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 16, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 16 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.0600 |
| Return 1D (%) | 2.4876 |
| Return 1W (%) | 9.5745 |
| Return 1M (%) | 35.5263 |
| Return YTD (%) | -66.6126 |
| Return 1Y (%) | -73.2815 |
| Annualized volatility (%) | 95.0496 |
| Beta vs SPY | 3.1292 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.9241 |
| Downside deviation (rf=0, %) | 64.7871 |
| Sortino (rf=0) | -1.3557 |
| Historical VaR 95% (1D, %) | 8.7111 |
| Historical ES 95% (1D, %) | 11.7324 |
| Correlation vs SPY | 0.5210 |
| Tracking error vs SPY (%) | 87.8487 |
| P/E (trailing) | N/A |
| P/B | -21.21 |
| EV/EBITDA | -4.62 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.42 |
| MA50 | 2.2436 |
| Close vs MA50 (%) | -8.1833 |
| MA200 | 4.0625 |
| Close vs MA200 (%) | -49.2920 |
| RSI (14, Wilder) | 48.3172 |
| MACD (12,26) | -0.0820 |
| MACD signal (9) | -0.1049 |
| MACD histogram | 0.0229 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 308, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.0600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.4876 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.5745 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 35.5263 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -66.6126 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -73.2815 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 95.0496 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.7871 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3557 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.7111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.7324 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5210 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 87.8487 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.1292 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9241 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4224 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.3172 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0229 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.1833 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -49.2920 -> Clearly below the moving-average trend level.

## TAILWINDS

### The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Summary: The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5>

### TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Summary: TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5>

### TMC shares jump 13% after NOAA certifies deep-sea mining application
- Summary: TMC shares jump 13% after NOAA certifies deep-sea mining application
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQUHpwNXp0STFYek1IVkU1MXdOZzJsNWFyUmp0SGh0TE90d1A2UExCcnRBYXlLVURiV0tWQ0ZEM1BqNTB6RjFtUWtsd2ZybHppc1h6OHV5Tm9pc1RnZXRyTklFai11MUFFcU55bU1NaWdPQ1NWeDcwWVo3YzN6eW9MSjNTbnZwcVZBcmJRbWs2MTdGdw?oc=5>

### TMC the metals company Inc. Announces NOAA Certification of USA-A Deep-Sea Nodule Application
- Summary: TMC receives NOAA certification for its USA‑A deep‑sea nodule application, supporting future exploration and extraction.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5>

### TMC jumps after NOAA certified its deep-sea permit application (TMC:NASDAQ)
- Summary: TMC's stock rises after NOAA certifies its deep-sea permit, signaling regulatory approval for mining operations.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5>

### TMC the metals Co publishes year-end shareholder letter on company website By Investing.com
- Summary: TMC releases its year-end shareholder letter, outlining strategic resource importance and future outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQZVdjNEZYenY0d3lScXR2dVVKZzU4dUJqUy1NMlA1dHh6NW1WSXYxY2NJQVpiX2gtamNEUVVSd2lZQms5R1VrTDVoVWljRExrNnFZcXRjN3EwdHI2RTcxWklxYzNmR1h6MVEzRDRWMVdWTmk0TEtibnRyRkNDSldDOUtMUDJ4NEowZDA4emdWaXMwWnpmNDBiN0I1UXpJSHA3YmwzOFpyX3Z4TVRUY3BOTUxqOUxmTjloeFhHQ2M2c0xINzhWWk02MWRCYTAyMGM?oc=5>

### TMC the metals Co publishes year-end shareholder letter on company website
- Summary: TMC publishes its year-end shareholder letter, highlighting strategic resource importance and future plans.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPbHM3VkF1TnBPclpoNmdkRDQwbGFRMGVwSkt6OHNOT2NXLVd6bGxlN2pTUFkya21MNldPTUxla0lRcmJ3b3BxR3luOFZXbEthUkctbF9kaENpS2pGR3Q1X2Y5cjZVc3pTSkNGOEYtTjUtVVNwUGMxU05rNl9tQkRyWEJOLXlIRFlhajFFaGlpVkxDVWhtVHk3Q2dOZVhucVh0d0gzeWlWVW4zRFR6N3JwX1NrVnlIUHRzSEFQRFozbE5pa0QyZlpYeUFtQ2ZlMU0?oc=5>

### TMC Publishes Year-End Shareholder Letter Highlighting Strategic Resource Importance
- Summary: TMC releases a year-end shareholder letter emphasizing strategic resource importance and future direction.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAJBVV95cUxPRjdudHVsajRmSGlMeTI3WWYtOWZpSnM5UkJMakdHeUxZVVRUS3Q3emYyRThGUVpPa05TTjZMeFlrV0RaZ2VaNnJvSkJ3TVI0RFBYaDNnd0ItUmQ5SkhUcGI2SGYza1ZhU3FnSEtSTUVmU2ZBYW96Ui1vT1d6dWxjdjRtNk9VRkh6Rm1mTW94UG1zbEVZMlhHRGF4WGRTdVVrNjJjdVFUWDd5TFNjUUZ1a0doazUxMWNsTFdsUjFXbDhOeDB0Y1VaMVk5SjczbUJSYzR2dE15S19JcUFSRVcyUGstVkdiYm50RU4zTmhfYTlLSkRzRE1PYlB1YUFESVVvdF80UFpfdzhscFFrOHNNLV9jYzAzcXoy?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals company Inc. Published Year-End Letter to Shareholders Entitled Miles Below the Tape
- Summary: Year‑end shareholder letter outlining future outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbXRwb0dHTUs2ek1LZWxMeElWcWotckFDMUZicTFDS1dGT3BQXzBmNGt0ZFdOUkwzM0FQbmlSOFUyN3FFLWY3NlJOakdCZ29lQUZiejhvLWpmY3R0NkFXa3lfM3NsYnF3LUpCM0hOQURDeWtaOGN1SFRlR2dmTnVEeGY2RERYRjU3aXZrVmo5eDNiSXFUcDRTZ1g5M040WlQ3RlJNVnEtcWlzVElJSUVJdVJ5TTMxb0lFOUhZ?oc=5>

### TMC the Metals Company CEO Sets Out Deep-Sea Mining Strategy and Cost Targets
- Summary: CEO announces deep‑sea mining strategy and cost goals.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOQTZEOEpJNXBaUEwtU2UzRzJPTnY3eVl6VWtSb3N3OTJ3UXhTUWFJU09jMmV3ZlZBa1RMR3R0QlNfMUxDN1lIc2Q3ZmRDYnhxdjlxNnNJWjc5dWVOZlhTS3VzM0l3Z3M2UEI4amtnSXNVdjl5Q3hrWUhIdG50VzV0NE9pZERCdk1RLWxkTjJaYWN4eVVYMjlXNkRLZmY3eUYwbzl6ZUNUVk8xYmtFcUZ4Z3JJbXJTNTB0N3RuVzRKLUdrQm80ZEpwa0N4NER3LWNWdnRFeFR3?oc=5>

### TMC: TMC the metals company Inc. filed SEC Form 8-K: Regulation FD Disclosure, Financial Statements and Exhibits
- Summary: TMC filed a Regulation FD disclosure with financial statements and exhibits, providing updated company information.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNdFE5bzhEVlBnU2Z3YmN3SzFNMmdNOTRsY2Rlc3BmNGJ5aTBBLXlUQ1RWOUFULXA0N2NyOFBDd1BrOHlTMmotR3VCek9Nbi1WZ1dSY0ViSG83clpYSHU1WGdjQTctVU5NVDJjbmItWm1CcWhfTFNNQnViTk5sOGRnZjEyRjVQS2JJSlp3QUJoQ19kRXpnSmpqeGFZMHkzNnRT?oc=5>

### TMC the metals company says NOAA certifies its consolidated USA-A deep-sea application
- Summary: NOAA certifies TMC’s consolidated USA-A deep‑sea application, enabling commercial nodule recovery under U.S. law.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5>

### TMC Metals Moves Closer To Deep-Sea Mining After Major NOAA Milestone
- Summary: Further NOAA approval advances TMC’s deep‑sea mining project timeline.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5>

### Why The Metals Company Stock Rocketed Higher Today
- Summary: Shares surged sharply, reflecting positive market sentiment.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOVTgzdEJOeUdqY0hpeDdtOElHa3dITHVMbmVVaHo3dkg4cEdsZWMyakc4OE1Ec2Vmblh6TVo3ZHU5T2VKal9zdmJmeUd0NHY2SDZkNFloY3gtcVVoUTV0LVE1MnZndUZiUlFZaWN1QlJ5UEJTV1dsNzByNzdvcEVzcTRQZVVNNlZhaWRkcU1zWVl6cnhBdzRXdnFvVlFrVGM?oc=5>

### TMC Is One Step Closer to Deep-Sea Mining-What Could It Mean for the Stock?
- Summary: Progress in deep‑sea mining could boost future revenue.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOZXhsQlFTRzluNlRscWhSMjNpbTFlRFZYLXNsYzRCeDJwRGJvUkI2eWozNncxSVJYZWM2ZTBkN2EwSndsYXpsYTgzN0IwNFFHQ0tJUUpFWGl2UDVnTzNEZlpWY2lZVGVvQy1TMTNpMHFjVEtQbU5ZNEFEanFjUDdaMDU4NmNHdXJpSUtkZy0zWVRvQ0haQmJaN0hrNkFTRkxsYkVpVzBfR05mc2REZkptRjNQc3p2WVJrLWRQWGF5LWdGYk5XSVREX29TM2prOGNy?oc=5>

### TMC Stock: An Insider Bought $1.9 Million Under $2 a Share
- Summary: Insider purchase indicates confidence in company value.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5>

### Why Is TMC the metals company (NASDAQ:TMC) Penny Stock Trading Up 7% Today? Critical Minerals Rally Lifts the Seabed Miner
- Summary: Stock rose 7% amid critical minerals rally.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxQTFExZXQ4c3FIdHlOaU9VX2JPR1pISUR1N3BOZlY0Mms3SHAyTUowVDdvUkJ5d3pQcWxOM241TE1xd2ZyZVE0SU5HenZRWXVnY25KN3lGOVZoX0NkWjU0YmVZeDdoV1FQTjVLek1YWmE2dnJTcF9nclJNaGJ4RUs5YkJucXE4ZlJyME5pSU95dEFUeTQwXzBldzd4OEdRYXFrVTV4T1JSYXNJZi1XYXdpSUU4ZXRuTXg1NXdzb1FNanBtTUJfLUM2Um9ZTFk3WFlFM2Y3THppM1cyQWVodmZGT2tvbw?oc=5>

## RISKS

### TMC the metals company (NASDAQ:TMC) Penny Stock Trading Down 6% Today After NOAA Certification Rally
- Summary: TMC shares fell 6% after a NOAA certification rally, indicating a short-term market decline.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxORGVaZWk3NDBUSFVVMXhyc0NJTE9MaU5VNnVTTVVkbWpucFo1UUxmVWtUQ0s5VFYyalRwQzZjRmU1d01aTEw5X0tNZkw1aVpXaVo2TENydDNjcG05NFRVMjR6VlRyemdRSEowck5tSFYyZ25PMmQ0LXBEcWN6c0JURWJWOUxfT2pILXN1ZDVJZm5hTkdIU3c4eGJLeTF5TExvRUlmS0JsYnVfa0I2cDhOblJVUXZoY3JuWm1OWWdVN1J3X2RDMk5Z?oc=5>

### The Metals Company Edges Up 0% After Early Fade
- Summary: TMC stock remained flat after an early market fade, showing no significant movement.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNWnBvZ1FZUmtkcGt2VF9ZMHMzelRMaWVSZVQxQllpVWdoMDFvanlvU3pTRHFXMHBHVU5STEtvc2k5bll6RXBObV9jekVGLTdpZXk4cG1tdU1Za3h3b0hLTDlUeG9STjJxVUliWEJkUXFMaTNYbi1Zc3F3X1dSal9YZTFTalM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-21.21** | **-4.62** | **N/A** | **1,188,585,216.00 USD** | **-73.28** |
| MP | N/A | 3.66 | 115.59 | 190.90 | 7,144,980,480.00 USD | -24.93 |
| LAC | 3.40 | 0.29 | -21.41 | N/A | 449,028,384.00 USD | -76.02 |
| VALE | 60.81 | 1.07 | 1.86 | -3.90 | 41,408,577,536.00 USD | -24.24 |

Peers fetched as_of: 2026-12-23; TMC reuses existing data (market data as_of: 2026-12-22); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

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

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQUHpwNXp0STFYek1IVkU1MXdOZzJsNWFyUmp0SGh0TE90d1A2UExCcnRBYXlLVURiV0tWQ0ZEM1BqNTB6RjFtUWtsd2ZybHppc1h6OHV5Tm9pc1RnZXRyTklFai11MUFFcU55bU1NaWdPQ1NWeDcwWVo3YzN6eW9MSjNTbnZwcVZBcmJRbWs2MTdGdw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQZVdjNEZYenY0d3lScXR2dVVKZzU4dUJqUy1NMlA1dHh6NW1WSXYxY2NJQVpiX2gtamNEUVVSd2lZQms5R1VrTDVoVWljRExrNnFZcXRjN3EwdHI2RTcxWklxYzNmR1h6MVEzRDRWMVdWTmk0TEtibnRyRkNDSldDOUtMUDJ4NEowZDA4emdWaXMwWnpmNDBiN0I1UXpJSHA3YmwzOFpyX3Z4TVRUY3BOTUxqOUxmTjloeFhHQ2M2c0xINzhWWk02MWRCYTAyMGM?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPbHM3VkF1TnBPclpoNmdkRDQwbGFRMGVwSkt6OHNOT2NXLVd6bGxlN2pTUFkya21MNldPTUxla0lRcmJ3b3BxR3luOFZXbEthUkctbF9kaENpS2pGR3Q1X2Y5cjZVc3pTSkNGOEYtTjUtVVNwUGMxU05rNl9tQkRyWEJOLXlIRFlhajFFaGlpVkxDVWhtVHk3Q2dOZVhucVh0d0gzeWlWVW4zRFR6N3JwX1NrVnlIUHRzSEFQRFozbE5pa0QyZlpYeUFtQ2ZlMU0?oc=5
- https://news.google.com/rss/articles/CBMimAJBVV95cUxPRjdudHVsajRmSGlMeTI3WWYtOWZpSnM5UkJMakdHeUxZVVRUS3Q3emYyRThGUVpPa05TTjZMeFlrV0RaZ2VaNnJvSkJ3TVI0RFBYaDNnd0ItUmQ5SkhUcGI2SGYza1ZhU3FnSEtSTUVmU2ZBYW96Ui1vT1d6dWxjdjRtNk9VRkh6Rm1mTW94UG1zbEVZMlhHRGF4WGRTdVVrNjJjdVFUWDd5TFNjUUZ1a0doazUxMWNsTFdsUjFXbDhOeDB0Y1VaMVk5SjczbUJSYzR2dE15S19JcUFSRVcyUGstVkdiYm50RU4zTmhfYTlLSkRzRE1PYlB1YUFESVVvdF80UFpfdzhscFFrOHNNLV9jYzAzcXoy?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbXRwb0dHTUs2ek1LZWxMeElWcWotckFDMUZicTFDS1dGT3BQXzBmNGt0ZFdOUkwzM0FQbmlSOFUyN3FFLWY3NlJOakdCZ29lQUZiejhvLWpmY3R0NkFXa3lfM3NsYnF3LUpCM0hOQURDeWtaOGN1SFRlR2dmTnVEeGY2RERYRjU3aXZrVmo5eDNiSXFUcDRTZ1g5M040WlQ3RlJNVnEtcWlzVElJSUVJdVJ5TTMxb0lFOUhZ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOQTZEOEpJNXBaUEwtU2UzRzJPTnY3eVl6VWtSb3N3OTJ3UXhTUWFJU09jMmV3ZlZBa1RMR3R0QlNfMUxDN1lIc2Q3ZmRDYnhxdjlxNnNJWjc5dWVOZlhTS3VzM0l3Z3M2UEI4amtnSXNVdjl5Q3hrWUhIdG50VzV0NE9pZERCdk1RLWxkTjJaYWN4eVVYMjlXNkRLZmY3eUYwbzl6ZUNUVk8xYmtFcUZ4Z3JJbXJTNTB0N3RuVzRKLUdrQm80ZEpwa0N4NER3LWNWdnRFeFR3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNdFE5bzhEVlBnU2Z3YmN3SzFNMmdNOTRsY2Rlc3BmNGJ5aTBBLXlUQ1RWOUFULXA0N2NyOFBDd1BrOHlTMmotR3VCek9Nbi1WZ1dSY0ViSG83clpYSHU1WGdjQTctVU5NVDJjbmItWm1CcWhfTFNNQnViTk5sOGRnZjEyRjVQS2JJSlp3QUJoQ19kRXpnSmpqeGFZMHkzNnRT?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOVTgzdEJOeUdqY0hpeDdtOElHa3dITHVMbmVVaHo3dkg4cEdsZWMyakc4OE1Ec2Vmblh6TVo3ZHU5T2VKal9zdmJmeUd0NHY2SDZkNFloY3gtcVVoUTV0LVE1MnZndUZiUlFZaWN1QlJ5UEJTV1dsNzByNzdvcEVzcTRQZVVNNlZhaWRkcU1zWVl6cnhBdzRXdnFvVlFrVGM?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxNVEZ1OW5ZRUpxQ2tFbEFwcnJxT3VSN3NyV01vTEZrYVlFYmphdXF0bHVUVFk4MWlabGoySExuQlVfX3dJNFYzNEhkaGI0NHQ3QXlZTFpGSTBxcU93c21hdkVJWk9XNUJNNE9OUlZQcThzY2NVZFE3ekQ4cVZDSXpYdVRueUN5Zw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOZXhsQlFTRzluNlRscWhSMjNpbTFlRFZYLXNsYzRCeDJwRGJvUkI2eWozNncxSVJYZWM2ZTBkN2EwSndsYXpsYTgzN0IwNFFHQ0tJUUpFWGl2UDVnTzNEZlpWY2lZVGVvQy1TMTNpMHFjVEtQbU5ZNEFEanFjUDdaMDU4NmNHdXJpSUtkZy0zWVRvQ0haQmJaN0hrNkFTRkxsYkVpVzBfR05mc2REZkptRjNQc3p2WVJrLWRQWGF5LWdGYk5XSVREX29TM2prOGNy?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxQTFExZXQ4c3FIdHlOaU9VX2JPR1pISUR1N3BOZlY0Mms3SHAyTUowVDdvUkJ5d3pQcWxOM241TE1xd2ZyZVE0SU5HenZRWXVnY25KN3lGOVZoX0NkWjU0YmVZeDdoV1FQTjVLek1YWmE2dnJTcF9nclJNaGJ4RUs5YkJucXE4ZlJyME5pSU95dEFUeTQwXzBldzd4OEdRYXFrVTV4T1JSYXNJZi1XYXdpSUU4ZXRuTXg1NXdzb1FNanBtTUJfLUM2Um9ZTFk3WFlFM2Y3THppM1cyQWVodmZGT2tvbw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxORGVaZWk3NDBUSFVVMXhyc0NJTE9MaU5VNnVTTVVkbWpucFo1UUxmVWtUQ0s5VFYyalRwQzZjRmU1d01aTEw5X0tNZkw1aVpXaVo2TENydDNjcG05NFRVMjR6VlRyemdRSEowck5tSFYyZ25PMmQ0LXBEcWN6c0JURWJWOUxfT2pILXN1ZDVJZm5hTkdIU3c4eGJLeTF5TExvRUlmS0JsYnVfa0I2cDhOblJVUXZoY3JuWm1OWWdVN1J3X2RDMk5Z?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNWnBvZ1FZUmtkcGt2VF9ZMHMzelRMaWVSZVQxQllpVWdoMDFvanlvU3pTRHFXMHBHVU5STEtvc2k5bll6RXBObV9jekVGLTdpZXk4cG1tdU1Za3h3b0hLTDlUeG9STjJxVUliWEJkUXFMaTNYbi1Zc3F3X1dSal9YZTFTalM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
