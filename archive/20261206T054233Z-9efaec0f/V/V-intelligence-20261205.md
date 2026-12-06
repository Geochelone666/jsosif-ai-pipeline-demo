# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:47:19.606019+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 7 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 60.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 430.9700 |
| Return 1D (%) | 0.1487 |
| Return 1W (%) | 0.3282 |
| Return 1M (%) | -1.1000 |
| Return YTD (%) | 23.8518 |
| Return 1Y (%) | 32.7913 |
| Annualized volatility (%) | 23.3319 |
| Beta vs SPY | 0.3180 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.3364 |
| Downside deviation (rf=0, %) | 14.4212 |
| Sortino (rf=0) | 2.1621 |
| Historical VaR 95% (1D, %) | 1.8407 |
| Historical ES 95% (1D, %) | 2.9273 |
| Correlation vs SPY | 0.2057 |
| Tracking error vs SPY (%) | 25.0459 |
| P/E (trailing) | 34.98 |
| P/B | 22.48 |
| EV/EBITDA | 25.09 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.14 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.61 |
| MA50 | 404.3056 |
| Close vs MA50 (%) | 6.5951 |
| MA200 | 352.6223 |
| Close vs MA200 (%) | 22.2186 |
| RSI (14, Wilder) | 60.6113 |
| MACD (12,26) | 6.3641 |
| MACD signal (9) | 5.9330 |
| MACD histogram | 0.4311 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 430.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1487 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3282 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.1000 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.8518 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.7913 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.3319 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.4212 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1621 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8407 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9273 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2057 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.0459 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3180 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3364 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.1435 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6095 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.9813 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.6113 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4311 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.5951 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.2186 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa (NYSE:V) Stock Price Up 1.9% - Still a Buy?
- Summary: Visa (NYSE:V) Stock Price Up 1.9% - Still a Buy?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQeWlON29kZDhrWHpieFJ1dWdpaVFsUUc4dnRTTEt4eDRmMzZPYWpKY3cxMkNOdE82eDNWd3BlX0hBNmxpSHNyR2c4dHhuUDdQc2NNRDVXQ1ZKTkhzNzJzdUZSVmk2M2hJUFFvTEkxajh2cjIxTklHN1NsOTJHdEdGWDNrdDI5RVVvS3U1U3Iwcjd6OFhXV1hSMGgtSEdaZXIxY2RB?oc=5>

### Visa cardholders from abroad can send one bag from Seoul to Busan free through Feb. 28, 2027
- Summary: Visa offers free one‑bag shipping for cardholders traveling between Seoul and Busan until Feb. 28, 2027.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNcU9BYUZINXB1LTlyekRzeXVWWDNtM3ZCWjYzSXBXSUR1SUMxb1ZyV25WXzhmcHlRenpEbDlPUGlseDNidUFVenlGazhOUHlpMm5famtwYUpaUkZOTlhSMm4wZ1NhN21WS2g2M3lqdGRoOE5VcFR1YXNwMkFEVjlvZnA4UkF6dld4bnNXUUhIUkRrZm4tdWFDVzZUdUJqLXhPM0stSkU0eG91a0ViR3JqZEFhMkljTlVY?oc=5>

### Visa (V), What Is Behind The Fresh Attention?
- Summary: Analysis of Visa’s recent market focus.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5>

### Visa CFO: Trust Is “the Unlock” for Agentic Commerce. The Stock Is Already Up 23% This Year
- Summary: CFO highlights trust as key to growth, noting strong stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5>

### Visa (V) CEO Ryan McInerney earned 61,887 performance shares and separately sold 5,875 under a trading plan.
- Summary: CEO’s share compensation and trading plan activity.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0FVNmRtM0hTWjl3eXV2NHVsRlNoMjFtaUctX1RkYXE5dVk3M0RIWkFIX1lDZHprTHRyNU5SdnRYWTZPT05Db2JqX3ZieEEtMGo0eThqQmc0bThfbVRHc2s2WndSMkd0RXFGUW55UFRvNWV1Q2xMcWhNSU1ZSHZDdVI1VC16elRjNThzU0xoanN5NDMwV0NFV0NXa1hmV0tP?oc=5>

### After a three-year performance period, Visa (V) counsel Julie B. Rottenberg converted 10,967 earned shares.
- Summary: Share conversion by counsel after performance period.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9WZzFoUDZmblJPTFlPbjVLV19mamJrSmNiR2l3T0VQQ3dtbUc3ZDBiT2JkXzlsd3p6VGZmVHJsR3lhSDZoOXpmUkNvTWQ0NjFqX000MnozN0JJZHJDTFJIQVhFR1ZJRk5VUjNBQThmWjh6TkE1NzVxSFozQTdkRnhhUFV6MGMwdkJZUjNkWlMyeFJYbFpHZ1p0VHBScWFm?oc=5>

### Visa is extending a decade-plus debit relationship with Arvest into credit processing.
- Summary: Extension of debit relationship into credit processing services.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNSDI0MHJNY1BPUkJCNDBfcGdSZlNfQ1lZSHItSnlJeU8zRTNtVVJqN3RHcU1ibWRmTk91QnlpMG5jMFRnMGpSeHhHa1NRVzlwb3NsS3Q0QlVuZ3dsZ2o3NDBUaWJLdl8wTDh4RGMxUG5ZOGtzSFhPUVFKN2FzU3pUTVJNemFHcXF1REhrYUxfT1pXTl84VXo5WVRSQXg?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (NYSE:V) Stock Gets Price Target Bump from Seaport Research Partners
- Summary: Visa (NYSE:V) Stock Gets Price Target Bump from Seaport Research Partners
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxNMDBqemFpakNNdmU3NkZjT0ljNW5mRWNGSURIdm5SMjJCOWJzLXgxanJSd21JZndRNWZrXzFDLWdTU2lxOXd6QnUxNkV0WHhXRnRBQjBTbkpKaEdjbE92Tmk1MVpsX01fNVZOYUZRcElndG8zbmxEY0Nmd0RpdHI2OF9VS1R6cV9rTEJmUmI2OS1samdBeklBQ2xqeHk5aVZfQkM2RlBEZ0hHZHJzczc3Tk8zdEVqcGU4MHJoYkJkUWxlRUdCU0xlLWVXUWd1Zw?oc=5>

### Visa (NYSE:V) Stock Picked Up by Analysts at Guggenheim
- Summary: Visa (NYSE:V) Stock Picked Up by Analysts at Guggenheim
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQSjZXRmt1Q21zVGxqblRmSVpCbWFRQlRNTDdLLVpReFFjcEF3TXR3bEg1dm5mMnliS0JmaVZ0UkppYkpsZEprcEV1MWY1aEhKNnBTRHZ5UWJFTzh2YndyMWlhTzdJQndCaWJQQm9Jd0VlMzVJeUJHZHZpNmdkajlkRnJVN0lSX1hVcmVBQ3RHRktRNGFDelZwT2hJb2ZzMnVQeTN2TDk3b3c1S2prVmctY1FwRlJaQQ?oc=5>

### Visa finds cross-border flows grew, while partner diversity slipped in 23 economies
- Summary: Visa reports increased cross-border flows and partner diversity decline.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5>

### Visa (V) risk chief Fabara sells 6,902 Class A shares at $423.99 each.
- Summary: Insider sale of 6,902 shares by Visa risk chief.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5>

### Visa (V) tech president Taneja sold 19,239 shares at average prices of $424.03, $426.28 and $426.87.
- Summary: Insider sale of 19,239 shares by Visa tech president.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOYklRV05heEEyRUFEWEVzNWhpRHg0Tm5NeklGSG1RbkY4N3JaWWpLUWtqZE01b2VFQUhCdzVBOG1PZjRHMXJJVEVYN3N6M2U0RFJZVmFRQ3JfdkVqN0hCa2dGYVdxcUp5NmVUNWNFVGFaejVIS3RSNjdTVnpLRklkQThpTFJIN0k3dGFiS3FTUFVoeG9ZMVl6bkRWR0loVXZM?oc=5>

### An earned performance award at Visa (V) converted into 28,202 Class A common shares for CFO Chris Suh.
- Summary: CFO Chris Suh converted earned performance award into 28,202 shares, increasing share count.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNeUthbWtUWGx5Q2xQa3FiN2x4cElhYWE2NXZDY2hnOW9UMzZwdlZZTkZmTHRYYnhYbFVMM3hqVER4SVRndFJwcUF3NHo2YkpOWVJZZFVLZHVYTE54NUdfMFg2cXB5QkplRGNHR0lGaHA2dmRLN1NxU1ZrdHBIdjFPR3R5RF82am1ERy1INXlGRmxaUi1pUmNkNHpSMjk3di1q?oc=5>

### Visa (V) technology president Rajat Taneja earned 39,169 shares based on three years of performance.
- Summary: Tech president Rajat Taneja earned 39,169 shares after three years of performance.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQRm1iMGJzczJRZzRxekF1aHpTbzc0enBWV0labElRU2c0THFnWEdBQ2lTeERXVUJrM3F3QkVoUlZuV3Jza0RydDBzeHh0dzMyN1l2eHMxbnNvU2xxTHdvSnVJYk41UzA1ZjM1M1BLOV9nR2Jxbk1rVHJhSzYwRGNjN3B3R0ZpdktRRmtrOG5vR2dNZmZabFBLRjh4NTdXR21L?oc=5>

### Visa (V) vice chair Mahon reports 11,939 shares delivered or withheld to pay the exercise price or tax liability.
- Summary: Vice chair Mahon delivered or withheld 11,939 shares for exercise price or tax liability.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQT2Vqdk9oVWZ2RllTZDhkUlJiS1hubUZJZXpsVUV5Z0laSnluUmVaNGhKai1kOEpHV1l5d3JweFlQdXBjWGpQdFh5TEtDbGktZXhZTnZFeDU3d0tKVEd5WVlnNjJwWGc0R05ZTl9PT3FHMkZxQzlJY2o0SVdBSjBVbTRzdVFOWFo2S3VjSm5rdUViZEtydHp1T2Y4OUgyMGZm?oc=5>

### BioCatch tools protected more than 760 million users at Q3's end. Visa has completed its acquisition.
- Summary: Visa completes acquisition of BioCatch, expanding fraud‑prevention tools.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNdG1YLURBQUF1cmhoNGNOeXNvdEdFSGd1TnJXcHdUQURpbVN2Q3dBal9Zdlc4T24tMkZYYkM5NU1SN0ZUTnZXZGwwaV94SFRJQXl5NVcyc3NEYk1QdWNqTEhVM1BGNnlpMnQ4dkljUURmb0dnYmY1RW1Ra3NGRlhYM3I3U3JudkE4MnlpRmtR?oc=5>

## RISKS

### Is Visa Stock Increasing Your Market Risk?
- Summary: Analysis suggests Visa’s stock may add volatility to a portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5>

### Visa (NYSE:V) CEO Sells $2,517,437.50 in Stock
- Summary: CEO sold over $2.5M of Visa shares, indicating insider divestment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPMDU3NjUzdmpFekpMNlp1QnlGcEw1S2VheTZsSGVVd0d0ZkVRNjNxMUwySW13VlNNMldWcW5HcUVReG5TdUZkYmRBV0VFNkc2eHpYSG5FQ1hWZ2F6NHJqMjU1UXhYWTFqMHV4Qm5yOW5sZzJseDdwRk9ZcmpfbmZMOFpza3JPRExBY3NLZnpGeFk5WUVuT2ZsbGFBQWk5WW1WMHVHbg?oc=5>

### Visa blocked 60% more presumed fraud by value in U.S. | V Stock News
- Summary: Visa reported a 60% increase in blocked presumed fraud in the U.S., enhancing security and protecting cardholders.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY3hCeENRUjBHYjBtR09aYTdNTHptSGF0YXNhbGpuVE52ZVNLUUIxcU1DME1tMnJwdE1MOEVkZGlnNlp3V3RyVnVBYmlFWVRUWm53c1N2Tld2bjNZUEhXcFFfMEVIOGZBQTB6YkYyMk9KaGVMSHplSTV1aFByVXVEOVY3Ym9WeWxrSk1aT1dDYVJTVFhpTVdpbVo1RDdFRlBPc3N5d3JlUmtwUUNrb21BTXFBaXMzX1p3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.98** | **22.48** | **25.09** | **13.20** | **804,103,847,936.00 USD** | **32.79** |
| MA | 34.96 | 86.28 | 25.86 | 14.00 | 581,997,953,024.00 USD | 23.98 |
| PYPL | 10.98 | 2.47 | 7.93 | 2.00 | 47,771,156,480.00 USD | -5.79 |
| AXP | 17.41 | 5.79 | N/A | 11.30 | 207,227,387,904.00 USD | -15.80 |

Peers fetched as_of: 2026-12-05; V reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiowFBVV95cUxQeWlON29kZDhrWHpieFJ1dWdpaVFsUUc4dnRTTEt4eDRmMzZPYWpKY3cxMkNOdE82eDNWd3BlX0hBNmxpSHNyR2c4dHhuUDdQc2NNRDVXQ1ZKTkhzNzJzdUZSVmk2M2hJUFFvTEkxajh2cjIxTklHN1NsOTJHdEdGWDNrdDI5RVVvS3U1U3Iwcjd6OFhXV1hSMGgtSEdaZXIxY2RB?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNcU9BYUZINXB1LTlyekRzeXVWWDNtM3ZCWjYzSXBXSUR1SUMxb1ZyV25WXzhmcHlRenpEbDlPUGlseDNidUFVenlGazhOUHlpMm5famtwYUpaUkZOTlhSMm4wZ1NhN21WS2g2M3lqdGRoOE5VcFR1YXNwMkFEVjlvZnA4UkF6dld4bnNXUUhIUkRrZm4tdWFDVzZUdUJqLXhPM0stSkU0eG91a0ViR3JqZEFhMkljTlVY?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0FVNmRtM0hTWjl3eXV2NHVsRlNoMjFtaUctX1RkYXE5dVk3M0RIWkFIX1lDZHprTHRyNU5SdnRYWTZPT05Db2JqX3ZieEEtMGo0eThqQmc0bThfbVRHc2s2WndSMkd0RXFGUW55UFRvNWV1Q2xMcWhNSU1ZSHZDdVI1VC16elRjNThzU0xoanN5NDMwV0NFV0NXa1hmV0tP?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9WZzFoUDZmblJPTFlPbjVLV19mamJrSmNiR2l3T0VQQ3dtbUc3ZDBiT2JkXzlsd3p6VGZmVHJsR3lhSDZoOXpmUkNvTWQ0NjFqX000MnozN0JJZHJDTFJIQVhFR1ZJRk5VUjNBQThmWjh6TkE1NzVxSFozQTdkRnhhUFV6MGMwdkJZUjNkWlMyeFJYbFpHZ1p0VHBScWFm?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNSDI0MHJNY1BPUkJCNDBfcGdSZlNfQ1lZSHItSnlJeU8zRTNtVVJqN3RHcU1ibWRmTk91QnlpMG5jMFRnMGpSeHhHa1NRVzlwb3NsS3Q0QlVuZ3dsZ2o3NDBUaWJLdl8wTDh4RGMxUG5ZOGtzSFhPUVFKN2FzU3pUTVJNemFHcXF1REhrYUxfT1pXTl84VXo5WVRSQXg?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxNMDBqemFpakNNdmU3NkZjT0ljNW5mRWNGSURIdm5SMjJCOWJzLXgxanJSd21JZndRNWZrXzFDLWdTU2lxOXd6QnUxNkV0WHhXRnRBQjBTbkpKaEdjbE92Tmk1MVpsX01fNVZOYUZRcElndG8zbmxEY0Nmd0RpdHI2OF9VS1R6cV9rTEJmUmI2OS1samdBeklBQ2xqeHk5aVZfQkM2RlBEZ0hHZHJzczc3Tk8zdEVqcGU4MHJoYkJkUWxlRUdCU0xlLWVXUWd1Zw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQSjZXRmt1Q21zVGxqblRmSVpCbWFRQlRNTDdLLVpReFFjcEF3TXR3bEg1dm5mMnliS0JmaVZ0UkppYkpsZEprcEV1MWY1aEhKNnBTRHZ5UWJFTzh2YndyMWlhTzdJQndCaWJQQm9Jd0VlMzVJeUJHZHZpNmdkajlkRnJVN0lSX1hVcmVBQ3RHRktRNGFDelZwT2hJb2ZzMnVQeTN2TDk3b3c1S2prVmctY1FwRlJaQQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOYklRV05heEEyRUFEWEVzNWhpRHg0Tm5NeklGSG1RbkY4N3JaWWpLUWtqZE01b2VFQUhCdzVBOG1PZjRHMXJJVEVYN3N6M2U0RFJZVmFRQ3JfdkVqN0hCa2dGYVdxcUp5NmVUNWNFVGFaejVIS3RSNjdTVnpLRklkQThpTFJIN0k3dGFiS3FTUFVoeG9ZMVl6bkRWR0loVXZM?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNeUthbWtUWGx5Q2xQa3FiN2x4cElhYWE2NXZDY2hnOW9UMzZwdlZZTkZmTHRYYnhYbFVMM3hqVER4SVRndFJwcUF3NHo2YkpOWVJZZFVLZHVYTE54NUdfMFg2cXB5QkplRGNHR0lGaHA2dmRLN1NxU1ZrdHBIdjFPR3R5RF82am1ERy1INXlGRmxaUi1pUmNkNHpSMjk3di1q?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQRm1iMGJzczJRZzRxekF1aHpTbzc0enBWV0labElRU2c0THFnWEdBQ2lTeERXVUJrM3F3QkVoUlZuV3Jza0RydDBzeHh0dzMyN1l2eHMxbnNvU2xxTHdvSnVJYk41UzA1ZjM1M1BLOV9nR2Jxbk1rVHJhSzYwRGNjN3B3R0ZpdktRRmtrOG5vR2dNZmZabFBLRjh4NTdXR21L?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQT2Vqdk9oVWZ2RllTZDhkUlJiS1hubUZJZXpsVUV5Z0laSnluUmVaNGhKai1kOEpHV1l5d3JweFlQdXBjWGpQdFh5TEtDbGktZXhZTnZFeDU3d0tKVEd5WVlnNjJwWGc0R05ZTl9PT3FHMkZxQzlJY2o0SVdBSjBVbTRzdVFOWFo2S3VjSm5rdUViZEtydHp1T2Y4OUgyMGZm?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNdG1YLURBQUF1cmhoNGNOeXNvdEdFSGd1TnJXcHdUQURpbVN2Q3dBal9Zdlc4T24tMkZYYkM5NU1SN0ZUTnZXZGwwaV94SFRJQXl5NVcyc3NEYk1QdWNqTEhVM1BGNnlpMnQ4dkljUURmb0dnYmY1RW1Ra3NGRlhYM3I3U3JudkE4MnlpRmtR?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPMDU3NjUzdmpFekpMNlp1QnlGcEw1S2VheTZsSGVVd0d0ZkVRNjNxMUwySW13VlNNMldWcW5HcUVReG5TdUZkYmRBV0VFNkc2eHpYSG5FQ1hWZ2F6NHJqMjU1UXhYWTFqMHV4Qm5yOW5sZzJseDdwRk9ZcmpfbmZMOFpza3JPRExBY3NLZnpGeFk5WUVuT2ZsbGFBQWk5WW1WMHVHbg?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY3hCeENRUjBHYjBtR09aYTdNTHptSGF0YXNhbGpuVE52ZVNLUUIxcU1DME1tMnJwdE1MOEVkZGlnNlp3V3RyVnVBYmlFWVRUWm53c1N2Tld2bjNZUEhXcFFfMEVIOGZBQTB6YkYyMk9KaGVMSHplSTV1aFByVXVEOVY3Ym9WeWxrSk1aT1dDYVJTVFhpTVdpbVo1RDdFRlBPc3N5d3JlUmtwUUNrb21BTXFBaXMzX1p3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
