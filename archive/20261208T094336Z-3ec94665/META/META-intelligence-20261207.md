# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:46:24.668288+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 13, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 650.6000 |
| Return 1D (%) | 3.9795 |
| Return 1W (%) | 2.7042 |
| Return 1M (%) | 6.6295 |
| Return YTD (%) | -1.1839 |
| Return 1Y (%) | -3.0610 |
| Annualized volatility (%) | 42.8919 |
| Beta vs SPY | 1.3631 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.1623 |
| Downside deviation (rf=0, %) | 28.4958 |
| Sortino (rf=0) | 0.2443 |
| Historical VaR 95% (1D, %) | 3.9010 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4815 |
| Tracking error vs SPY (%) | 37.9930 |
| P/E (trailing) | 21.46 |
| P/B | 6.11 |
| EV/EBITDA | 14.59 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 18.30 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.01 |
| MA50 | 659.6418 |
| Close vs MA50 (%) | -1.3707 |
| MA200 | 626.5127 |
| Close vs MA200 (%) | 3.8447 |
| RSI (14, Wilder) | 55.1109 |
| MACD (12,26) | -2.3869 |
| MACD signal (9) | -8.6486 |
| MACD histogram | 6.2617 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 650.6000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.9795 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.7042 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.6295 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.1839 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.0610 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.8919 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4958 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2443 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9010 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4815 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.9930 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3631 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1623 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2969 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0131 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.4649 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.1109 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.2617 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.3707 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.8447 -> Slightly above the moving-average trend level.

## TAILWINDS

### Meta Stock Jumps: What's Going On?
- Summary: Meta Stock Jumps: What's Going On?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5>

### Meta Stock May Have Lost Its Muse Pop, but the AI Agent Hasn’t Lost Momentum
- Summary: AI agent momentum continues despite stock dip.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5>

### Why is Meta Platforms stock rallying today?
- Summary: Meta stock rally indicates positive market sentiment.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOTWNsZXNEOHNBTExtdERpVHQzaE14YUZ1MkE2QXltZGprV1BxYVVQd3ZfellMVEFvUElRSUNIb0xaUzhTcnFVT2l1SjNhV3ZodDh2bjRQWGFzTEZmWW0zaUlkRXIyMlltM29ZdjZoR2JNd2J5MnAtWjV6VWFnV08tblVYWHktaEY2MkJaMkpBbFZqVkZQWXAxSGNMb2w3WmNDQ0ZOaTdEWQ?oc=5>

### Why Meta’s stock is bucking the tech sector’s weakness and charming investors
- Summary: Meta outperforms tech sector, attracting investors.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5>

### Meta Platforms (META): Sands Capital Sees AI Driving Durable Advertising Growth
- Summary: Sands Capital highlights AI-driven durable ad growth for Meta.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPRy1LSmNJWURzQU1TYWtXNEo5a2FwUGNXUDI2NWF1cHp3Nk9KTzUtYlFyWHg4NEdrNkJrckx0cE9IUFktbDJmWVpybHg4cTBpYnNQbTV2dnduMFppSUZJY0xRVExxYlI0UzZjTnU3dHFqeU5tbHZKQXpYYXQtMDRzcUdFUlF0UmdYZ1lobXZzdm9RYndPVmZYdDRn?oc=5>

### Meta Platforms Short Interest Falls From October Peak
- Summary: Short interest decline signals positive market sentiment for Meta.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbDZVbXRFajNGc0JBY2VnbFU4VnRIQU8xSjVSRDA1TmQ1cTFySF85OXA0TWNmdmNlUVN6aTBvb2dsYlFSLUdDMU5qVXplTnZZYnhrV2RjeGxuY08zMGduTVZpdC1Xa3NsSDVCSU8xMFpfRVdYM1pvMzBWandaM2dzeTd2bktRc3JFUWFZc0RUOE9NRUpxNkNscS1xMG1wQnlzQTNFaWljMHFBQUR1bXVmck9lc3ZIRF80akdF?oc=5>

### Meta Platforms Stock: Morgan Stanley Says Market Is Underappreciating Core Ad Growth and Future Catalysts
- Summary: Morgan Stanley views Meta's core ad growth and catalysts as undervalued.
- Date: 2026-12-07 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQZUk3WmRQYzZla3ZaeHVoM3hCRktaTTV6UGR2N2ZHakZwYUdZUERYMkYzZnI3VnJaR3ItWndWd1pJZVVYMEp4LVBSQ1hkMkhaRmJRaW1NUlNLQ2lmVmdPT1F6aVRjLWVGOW1rMndEek00Wno3S1FDejNyTGJxLS1DRWJObVpJWmYwRTFsUTc4cjljTEVoWk01c3ZTaFN0QnVUOW9DZjRjcnVzcElHc2JXNVBFOE5WVWQ4TXEwU2xGcVd2MVkxU0IwVG05QmlLWkE?oc=5>

### Opinion: Meta Stock Can Retake Its $778 High at 18x Earnings. Its 5-Year Average Is 21x
- Summary: Opinion predicts Meta could reach $778 high based on earnings multiples.
- Date: 2026-12-04 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQaXl3dVpaa3NNMVZwbTd3aUhQdUY5U1c2dXJjbUJId2k3cERoTk5Qejd0eS1TcGVjX0F1TDkxMVZybWtqQUVxeTg5d29FZDBLcnA0Mm1GOUVPMUZCbXRYMkhheFRERWFmX2tSSnJlYllXbVZ0Vjk1OVFNZjY3bDl2MmkyQjVPY1FzcjQ4R3JrZHpkSnhnWlNjSkVtZHJ4UHRJYmRRZ1QzR2xsRzRrUFV3?oc=5>

## HEADWINDS

### Meta Stock Moves Lower: What's Going On?
- Summary: Meta Stock Moves Lower: What's Going On?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5>

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta's shares fell despite broader market gains, indicating potential concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5>

### Meta Platforms Has Been Dead Money This Year. Here's Why You Should Buy the Dip.
- Summary: Year‑long poor performance signals risk.
- Date: 2026-12-05 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQcGRIWXN3bWpISXo3T3Y1YTF3aXVzTmxXVnhpRmd6U1F1djhXTFlpcFdnc2ZGeWJJNTExNUZSN1RHRzB3SmM2ekJzTGZhWDB5R3p3amtNS2NuWHE5VWRQWGZPMHFVWlVlb0hxMUoyOFMxOXI3R2c4RFFXY3pwSVZ3TEZ0VVN4MFh1bDh2OTlNSzBOSkI3REcwc191aVVCR3lPWlE?oc=5>

## CATALYSTS

### Meta shares gain 4% as analyst points to early traction for Muse Charm
- Summary: Meta shares gain 4% as analyst points to early traction for Muse Charm
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPb3hEUFY5LU1yZkhab3htWjlPWWQtbTFuWjN2X0hzLXpvUXM0NUcxUzZsY0VHUGgwQTk4NVVWUzhYczVkVUtNYjUtdWdtQ0xxQVhFWjVuQ2ZqWEgzNEc2eUdvb24tcGRPNmRPMm1LZFhjT0xHa05XS3NoZmstY2MzTzJOZ0RuUDZReUwzZmR6dmkzdVZ4UUdWY0tHdFY?oc=5>

### Meta Platforms stock initiated at Buy by Stifel with $765 price target
- Summary: Meta Platforms stock initiated at Buy by Stifel with $765 price target
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQS2JjVjByNU5qR0JmZ3lzTlRzeDdVeHJtU0RYZ1BiemhJQ0x0ZnM3Mjk0c29pSVU5MEtBdk1zakF3ZWV4dEtZOTR5VE9iTmk0bklmYVpEajJ4SUVCWVJvbGh2R2UwbmVHcEN5NEozRV9oMnZ1ckgzWXZLMUFQdVpIcjEyM3ZGU3VWcVBNaEFfVVIzXzdRb2hLdE5jWUE0cXVad1paUXlGdm5XSnFhbEFJOHpJaVFOYkladVlIVkhsS1QwN1FPSWV4WQ?oc=5>

### Meta stock rises over 4% as this analyst reiterates 'Overweight' rating
- Summary: Meta stock rises over 4% as this analyst reiterates 'Overweight' rating
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNNDIzUkN6ZzUxNENrY3lXLVlSNGJRMkNvNXlkb3Fic2c2NVFNdW92ejNCR2pqY0MxSld0SEY4TlRHSEE1cDA1S0ZyaUNXZTZxMjllZzFVaTh3Z21jbmFhb3JvWENoQ3lGLTZwSXlGd1B0RUI1dUJ0WGJ0eDYySG5RRkMtRFpfaVU4LTh0TXMwYUZaMEloQVZlVnRaVlNqZU9qSzNwdzhlUQ?oc=5>

### Meta Stock Could Post Only Its 3rd Full-Year Loss as a Public Company. History Says What Came Next.
- Summary: Potential third full-year loss for Meta as a public company.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5>

### Meta Platforms stock rating reiterated by Morgan Stanley on ad growth, Muse opportunity
- Summary: Morgan Stanley maintains its rating for Meta, citing ad growth and Muse platform prospects.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxORU1FRjFQTW9XREpvd21WLW1LWm1Gc1NoMDZGR1N3UUxySEt6anBSTjBWZE4tS2ZlclRrVHRRVjYtXy1rWmFRbEZhQlRJWnlxcnUxa2VDRUJnLXNlX1l0dW9IcDlUeHI5bmQ5ZkVJa2d3RnNDNlRaUW13THo5Tl9YY1FlVWxONjRlc3U2OXdwTk9CSlUycGVIVVhjdWJNTTdTOVhCWVVLQkUxTEFVY2lTM2JIamFxanVwUXdMdmRGVnp3eGc3OWJDWXZ4Uk40Nnk4Zm5rNUxhQlptaDNuUG80?oc=5>

## RISKS

### Will AI Compute Deals Change Meta Stock Narrative
- Summary: Uncertain impact of AI compute deals on Meta's stock narrative.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFBnM1JHaTBZNEJGTmZZcFNacjFXdkFiRlNGa2dPYmQwMnRYLThOdFJ1aWZrLVBIbzFOWkFGN2dMYWlvdzNqR1VkNzFZM2VlMFBJZ0VfektSMXA?oc=5>

### Do You Really Understand Meta Stock’s Risk?
- Summary: Highlights potential risks associated with Meta’s stock, prompting investors to reassess exposure.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.46** | **6.11** | **14.59** | **26.10** | **1,663,090,425,856.00 USD** | **-3.06** |
| GOOGL | 15.03 | 5.36 | 18.55 | 24.70 | 3,537,598,414,848.00 USD | -10.13 |
| SNAP | N/A | 4.10 | 55.66 | 14.30 | 9,185,388,544.00 USD | -32.74 |
| PINS | 84.42 | 3.74 | 38.31 | 11.90 | 11,619,268,608.00 USD | -24.26 |

Peers fetched as_of: 2026-12-07; META reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQS1lmZVpLQTJRV1l6b2J3RHVISHRXVTRoRHRPYk1jT2J0WXZ6dHJQZ1Azb1lnUWJxdUtieHpRbkNVM3AxaF9xZktDdm1LUlVodkY5WHhyQzNYZGpoclNIdEp4bEJ6MU9EbXNDNGZEeTNuUWp6RTVyMXZxTnJrZk8ydmFBdlljZlpSSklYcDhibWhlVGVhV2c?oc=5
- https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOTWNsZXNEOHNBTExtdERpVHQzaE14YUZ1MkE2QXltZGprV1BxYVVQd3ZfellMVEFvUElRSUNIb0xaUzhTcnFVT2l1SjNhV3ZodDh2bjRQWGFzTEZmWW0zaUlkRXIyMlltM29ZdjZoR2JNd2J5MnAtWjV6VWFnV08tblVYWHktaEY2MkJaMkpBbFZqVkZQWXAxSGNMb2w3WmNDQ0ZOaTdEWQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPRy1LSmNJWURzQU1TYWtXNEo5a2FwUGNXUDI2NWF1cHp3Nk9KTzUtYlFyWHg4NEdrNkJrckx0cE9IUFktbDJmWVpybHg4cTBpYnNQbTV2dnduMFppSUZJY0xRVExxYlI0UzZjTnU3dHFqeU5tbHZKQXpYYXQtMDRzcUdFUlF0UmdYZ1lobXZzdm9RYndPVmZYdDRn?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbDZVbXRFajNGc0JBY2VnbFU4VnRIQU8xSjVSRDA1TmQ1cTFySF85OXA0TWNmdmNlUVN6aTBvb2dsYlFSLUdDMU5qVXplTnZZYnhrV2RjeGxuY08zMGduTVZpdC1Xa3NsSDVCSU8xMFpfRVdYM1pvMzBWandaM2dzeTd2bktRc3JFUWFZc0RUOE9NRUpxNkNscS1xMG1wQnlzQTNFaWljMHFBQUR1bXVmck9lc3ZIRF80akdF?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQZUk3WmRQYzZla3ZaeHVoM3hCRktaTTV6UGR2N2ZHakZwYUdZUERYMkYzZnI3VnJaR3ItWndWd1pJZVVYMEp4LVBSQ1hkMkhaRmJRaW1NUlNLQ2lmVmdPT1F6aVRjLWVGOW1rMndEek00Wno3S1FDejNyTGJxLS1DRWJObVpJWmYwRTFsUTc4cjljTEVoWk01c3ZTaFN0QnVUOW9DZjRjcnVzcElHc2JXNVBFOE5WVWQ4TXEwU2xGcVd2MVkxU0IwVG05QmlLWkE?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQaXl3dVpaa3NNMVZwbTd3aUhQdUY5U1c2dXJjbUJId2k3cERoTk5Qejd0eS1TcGVjX0F1TDkxMVZybWtqQUVxeTg5d29FZDBLcnA0Mm1GOUVPMUZCbXRYMkhheFRERWFmX2tSSnJlYllXbVZ0Vjk1OVFNZjY3bDl2MmkyQjVPY1FzcjQ4R3JrZHpkSnhnWlNjSkVtZHJ4UHRJYmRRZ1QzR2xsRzRrUFV3?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQcGRIWXN3bWpISXo3T3Y1YTF3aXVzTmxXVnhpRmd6U1F1djhXTFlpcFdnc2ZGeWJJNTExNUZSN1RHRzB3SmM2ekJzTGZhWDB5R3p3amtNS2NuWHE5VWRQWGZPMHFVWlVlb0hxMUoyOFMxOXI3R2c4RFFXY3pwSVZ3TEZ0VVN4MFh1bDh2OTlNSzBOSkI3REcwc191aVVCR3lPWlE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQVkZ6SmJ3cXhvQlN1aUFGVVpSNVUzM0J1UllkMEJETnRHSDlKX245UFFxQjNMc3dUYmhGMXhuMTJMQW1RN2Fqd1VDYS1NTDlZd3hOdjBtaTNoMF93aGFscjhMNHlBUFZHMzlHbTZhSkxFOUxWNmpmYU9WRG5TU0hVOFVQR0t5UV9keU1GVnFuM2NlLWxaRFppRl9zN20?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPb3hEUFY5LU1yZkhab3htWjlPWWQtbTFuWjN2X0hzLXpvUXM0NUcxUzZsY0VHUGgwQTk4NVVWUzhYczVkVUtNYjUtdWdtQ0xxQVhFWjVuQ2ZqWEgzNEc2eUdvb24tcGRPNmRPMm1LZFhjT0xHa05XS3NoZmstY2MzTzJOZ0RuUDZReUwzZmR6dmkzdVZ4UUdWY0tHdFY?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQS2JjVjByNU5qR0JmZ3lzTlRzeDdVeHJtU0RYZ1BiemhJQ0x0ZnM3Mjk0c29pSVU5MEtBdk1zakF3ZWV4dEtZOTR5VE9iTmk0bklmYVpEajJ4SUVCWVJvbGh2R2UwbmVHcEN5NEozRV9oMnZ1ckgzWXZLMUFQdVpIcjEyM3ZGU3VWcVBNaEFfVVIzXzdRb2hLdE5jWUE0cXVad1paUXlGdm5XSnFhbEFJOHpJaVFOYkladVlIVkhsS1QwN1FPSWV4WQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNNDIzUkN6ZzUxNENrY3lXLVlSNGJRMkNvNXlkb3Fic2c2NVFNdW92ejNCR2pqY0MxSld0SEY4TlRHSEE1cDA1S0ZyaUNXZTZxMjllZzFVaTh3Z21jbmFhb3JvWENoQ3lGLTZwSXlGd1B0RUI1dUJ0WGJ0eDYySG5RRkMtRFpfaVU4LTh0TXMwYUZaMEloQVZlVnRaVlNqZU9qSzNwdzhlUQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxORU1FRjFQTW9XREpvd21WLW1LWm1Gc1NoMDZGR1N3UUxySEt6anBSTjBWZE4tS2ZlclRrVHRRVjYtXy1rWmFRbEZhQlRJWnlxcnUxa2VDRUJnLXNlX1l0dW9IcDlUeHI5bmQ5ZkVJa2d3RnNDNlRaUW13THo5Tl9YY1FlVWxONjRlc3U2OXdwTk9CSlUycGVIVVhjdWJNTTdTOVhCWVVLQkUxTEFVY2lTM2JIamFxanVwUXdMdmRGVnp3eGc3OWJDWXZ4Uk40Nnk4Zm5rNUxhQlptaDNuUG80?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBnM1JHaTBZNEJGTmZZcFNacjFXdkFiRlNGa2dPYmQwMnRYLThOdFJ1aWZrLVBIbzFOWkFGN2dMYWlvdzNqR1VkNzFZM2VlMFBJZ0VfektSMXA?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
