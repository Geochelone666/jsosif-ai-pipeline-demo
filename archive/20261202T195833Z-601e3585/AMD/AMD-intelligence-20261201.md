# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:16:37.478890+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 8, 'ai': 9, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 463.7000 |
| Return 1D (%) | 8.3968 |
| Return 1W (%) | 12.2027 |
| Return 1M (%) | -8.1418 |
| Return YTD (%) | 116.5204 |
| Return 1Y (%) | 111.0029 |
| Annualized volatility (%) | 75.8001 |
| Beta vs SPY | 3.3024 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.3689 |
| Downside deviation (rf=0, %) | 50.1568 |
| Sortino (rf=0) | 2.0688 |
| Historical VaR 95% (1D, %) | 7.1739 |
| Historical ES 95% (1D, %) | 10.2670 |
| Correlation vs SPY | 0.6542 |
| Tracking error vs SPY (%) | 66.9459 |
| P/E (trailing) | 99.22 |
| P/B | 11.14 |
| EV/EBITDA | 67.66 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 26.37 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.96 |
| MA50 | 540.2624 |
| Close vs MA50 (%) | -14.1713 |
| MA200 | 436.4058 |
| Close vs MA200 (%) | 6.2543 |
| RSI (14, Wilder) | 46.7608 |
| MACD (12,26) | -27.4166 |
| MACD signal (9) | -23.5203 |
| MACD histogram | -3.8963 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 463.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 8.3968 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 12.2027 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.1418 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 116.5204 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 111.0029 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 75.8001 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.1568 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0688 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.1739 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.2670 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6542 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 66.9459 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3024 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3689 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.3737 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9573 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 99.2222 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.7608 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.8963 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.1713 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.2543 -> Clearly above the moving-average trend level.

## TAILWINDS

### AMD stock climbs on Waymo self-driving deal
- Summary: AMD stock climbs on Waymo self-driving deal
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPTXpJV05zLTE4WUNSQWFfSGpNTHdhN1k1cXhIZnRYM1dXNVBaY0xHTlFSR3lFUlZQZjZFR3pReFUxbWlqOEQ2SW9zVmFCYm5CaWxDNDZKLVlJVW5WM3lNWmxYc2MtUmRiZEFaSjNhMWFDcW1uVkJobXhHZmp1QzR1TE9DUTEtVnZfZ1FfTEJfTHhXcWZGOGZ0YU16X2dTWFFMR2lVR3NR?oc=5>

### AMD Stock Is Positioned for a Major Rally in 2027
- Summary: AMD Stock Is Positioned for a Major Rally in 2027
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQTTBKeFQ0WWhVcGxKR3dGa3JqcTUwWVFFV295aHl3aTBxV2ZVNS1EQ2pNWjNkS3U5d2MyX3BmdVBHblR3eGVCUDBBcEl0a1VJcEtaZFpBSVZ0SU1DT3hRSEREY1hCUFBjSFRLbXlNODRmV09vX1FvdmFSMWQ5SzRvZE80M2RkVVRvUTcxeW9MUFRfdW1IZkZaUUlhNjZ1QQ?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Shares Up 8.4% - Here's What Happened
- Summary: Advanced Micro Devices (NASDAQ:AMD) Shares Up 8.4% - Here's What Happened
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPY2E5d3VNeXlYTVEtcHhOVjBIenN6WW9ESFUzTVJuS0J6eEFoTk9fMFpJc0t4SXc5a2FvVG9POGwyNkI3MkRsUTF5YnZnZjRuS1Iwbjd1cVdiT1dTNzJ6Vlg5VFkwU2pzZElZdU5nd21Pd19vY1J5TXFoUUJGWHZpYnhmNEE4WVBRNERpTE5hZkZlN3J6STJ1MzQ3alk5VUwwal9fcU1GRzROSGhRalhNSG5PSkNhcGVvaWhhampUeXZIT1A4?oc=5>

### AMD shares surge 8% as Waymo taps chipmaker for autonomous driving platform
- Summary: AMD shares surge 8% as Waymo taps chipmaker for autonomous driving platform
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxOTE9yNzdpQUg3X3dMM3A4Q2R1cVRLMkpVdHV6YUl6eVpTVFRicnNtcTFNSk5XdmNVWVFBek5CMGZVNG1oZG5rQ0E0enpkYXlfVWFuRXpaN1g5eTFFX1pBYUNSai0yeGxMTWdwZ2lfX25JR2ZxOGhab0NiMVItNURDX29CWUZNa296RmpjZFhhMXdSeWR2WEMtSHJtbnJxSnl4Z2trNVhaa3l3VE5CQnBEV0ZFb0pRNUZmakowRWJpUVBxMFN2aEFEN1pMVQ?oc=5>

### What's Going On With NVIDIA, AMD, Broadcom Stocks Tuesday? - NVIDIA (NASDAQ:NVDA)
- Summary: Market movement affecting AMD stock among others.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOeEVZdVd2dDVoTFUyZ19TeTh2RTZIcDhoX3BrNWkxajdVYUZVdWs0TnhFSGhCLTBMQ3M4NXNKNnpfWnJFak43MmpHRnZneUJzLWhvYTlvUzNMVFBqQ2t5QlUtSlN6NG9RSVJqM09PZTd3YXF6TVI0VG42b29KSXZEZHZyRndRTGhkUlpYemtGd3RldWxWc3R1ajVXM1VfTW5WSXZVRmFNMkxsekc0d0E?oc=5>

### How AI Design Gains Will Impact AMD Stock Investors
- Summary: AI design improvements may boost AMD's market perception and investor confidence.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5>

### AMD Had a Negative November but It's Up 8% Today: Can the Buyers Get AMD Stock to $600 This Year?
- Summary: Recent stock rally suggests potential upside, though past month was weak.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOZXpMV25WX0x3cFlncVVUWXdkX0pSbk1KcWpobU1xaTZpd2I4M2QxSlkyU0FBMUNqZU9aU0JwVjRzUWpOSkVZdk5HZW43UHlBUm80SDRVaERReEtmOUpXUjY0NHE3d293NmtTN2hCX3FNVncwb1d3NV9xajZEanZ6TTRFWDVaOTBNb0otQ1BUaUYwbkp1aXR3Zy1UTExiTEs1SEJjRjdkeUx0SVBUVkwtRVcxMXI0V2pidmpjMkRHd1lzUFJNTGhueU51a3BpMFRyS1E?oc=5>

## HEADWINDS

### AMD Stock Is Down 35% Since October but Still Up 98% This Year. Buy or Wait?
- Summary: AMD Stock Is Down 35% Since October but Still Up 98% This Year. Buy or Wait?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnVJZGRTNVotSUhKcjZBVEJjbXFLeXlUSHMwMmZhZXpJS1FUUUlLaVJvMld2TGJhSFhYYzVmVHZwOEp5bHJCNzFrWW12NzFoUmNVLWEyX1dJU0pMUkJxTmhLM2F5MjFoUElaelF3NjZmS2VFa1NCYU9rY3NUM1BKZkRYeEhjbUFHMU0zNmhxZ0tEUk9KblphSXRPN0t4VTJnbGlveTdpNHNEaVZLUzdMY2drUjJRRFU?oc=5>

## CATALYSTS

### AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Summary: AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5>

### AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Summary: AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOUndHUkZtNjhZMXVOZFM5MlhzNW1neXIxa3BqSnExZ0U2TUstS1V4SE5Pd015VjVGSFdTS0pPd2x5dWdRNmtaZmYxd0dhcDhWeks4ejNKOWJDQkpQNU9vTXlHQVNucUV4ajE0bm9mXzVEcDlzNlQ5OGhld2FwN3pUVUlSa0pxSHA4T1FiNkM0Sk5uWlQzWkE?oc=5>

### AMD's Waymo Deal Is Bigger Than It Looks
- Summary: AMD's Waymo Deal Is Bigger Than It Looks
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQV1BPRndfZnQ5d1dieVgyMS1YX0Y5RVRIUjYzNGl1c1RXSWJqNXdneFFnTFEteXRLNklQeC13LW5vM1gyTG5wd1RvSXJ6YjByUmo2eEVFZkoyTy1WWlVvOWxuU3Q2YnNjUmJXbHlNcE0xeXdfdm9MalZzbFF1V2VKNEs0MmNOSE00Vk11WDh3?oc=5>

### AMD Stock Spikes Despite US AI Export Rules, Security Scrutiny
- Summary: AMD shares rise amid AI export rule concerns, reflecting market optimism.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5>

### AMD: New Era Starts Now (NASDAQ:AMD)
- Summary: Announcement of a new strategic phase for AMD.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTE94LXkzR3dmX1lQRU5QWXdNY3dtMXliSHBjdXhMdVZ2RlNua0k5Ymh4MkdZUnFDUTByeVFSNFJudVlFUF9WZWpkVFhLa3c0WU9LM2hjVlVHZGJwN1FDckdMTTFFRVcwWXdIVEEwTHJXN3k?oc=5>

### Why AMD Stock Is Up Today
- Summary: Explains factors driving today's positive stock movement.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPR05oSzZjU0NqZnBKMlVKWTUxbV9NbDY1NmxpZUlKRGlBYUc3TXc4RjJiT3doemk4VC1hMW9LV1FJbllDZEc2VXpaR0liNVZMZ2pzeFU1cDZQcTZ5YlUwMTNBU1JVa1hZSnZpSVlhMFphUWZqb1QyakJFNlZCNjVyR1M0emIxRXkyeEJsaQ?oc=5>

### $1000 Invested In Advanced Micro Devices 10 Years Ago Would Be Worth This Much Today
- Summary: Shows historical growth of AMD shares over a decade.
- Date: 2026-12-01 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5>

### AMD's Insider Selling May Be Distracting Investors From Its 2027 Growth Potential
- Summary: Insider sales may signal concerns about future growth.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQcWpER281TWJOeGFzZV8tcmJDOVRpUjhDTFBnVjRUcUpyX19PV0VsMzFqQU8tZHVEcGlxOUduT3doQ283Z0dza1dRRTBPN05ZV2REOFZibWptUGVtYzQ5SDVva20tVmR1ck16UWRaMmRtRjlnY1U5Z2d5U005MHRQRXNhS1ZUS0RERVFZLWExcnd2UEszYVFFWXk0MHpaVklnbkNqaDNQTy0tNXppc0g2VV9MMmJSZ0dDOF82ZUtfcmlhSFdUd2FOS05ndkl2a0hMOTNYWlFFWWhBZw?oc=5>

### Prediction: This Is What Will Happen to AMD Stock in December
- Summary: Speculates on AMD stock performance in December.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNQTR5dlR6Mlg1VG5rZl9ycURFc25BOFQ3NzhuWTlUa0RuQ3Zsd1hfOFFqVVFXU3Vwc2NFRldzRUtuQzVjZzByclpOOW9MeW56aWdaMWU0ZnlZOW1GcGtfVHV0UzllQlZnaHBVZXZ0ajhuYVctdnIyaGwtMHpfTmFsa1R6OC0zM3R5ZW1ad0VUTkFRSVFjQzJweFBnM09DbzFMejFOQ1VR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **99.22** | **11.14** | **67.66** | **44.70** | **768,546,242,560.00 USD** | **111.00** |
| NVDA | 15.95 | 13.78 | 15.28 | 103.20 | 3,681,451,769,856.00 USD | -12.71 |
| INTC | N/A | 2.84 | 18.04 | 20.90 | 326,261,243,904.00 USD | 56.31 |
| AVGO | 43.80 | 16.42 | 31.91 | 85.50 | 1,636,949,295,104.00 USD | -10.80 |

Peers fetched as_of: 2026-12-01; AMD reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipgFBVV95cUxPTXpJV05zLTE4WUNSQWFfSGpNTHdhN1k1cXhIZnRYM1dXNVBaY0xHTlFSR3lFUlZQZjZFR3pReFUxbWlqOEQ2SW9zVmFCYm5CaWxDNDZKLVlJVW5WM3lNWmxYc2MtUmRiZEFaSjNhMWFDcW1uVkJobXhHZmp1QzR1TE9DUTEtVnZfZ1FfTEJfTHhXcWZGOGZ0YU16X2dTWFFMR2lVR3NR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQTTBKeFQ0WWhVcGxKR3dGa3JqcTUwWVFFV295aHl3aTBxV2ZVNS1EQ2pNWjNkS3U5d2MyX3BmdVBHblR3eGVCUDBBcEl0a1VJcEtaZFpBSVZ0SU1DT3hRSEREY1hCUFBjSFRLbXlNODRmV09vX1FvdmFSMWQ5SzRvZE80M2RkVVRvUTcxeW9MUFRfdW1IZkZaUUlhNjZ1QQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPc1BZRjE4V1lBODV3RnpncGRxcUJydTlMajRZcjRpVVRLbmZwRHJnV0VZZnB5clotOGZOVktVTjJRTDhLOWVJQVQzRVdXUjFJdXhlT0RzWXZqZnlicUJqdi1WWjBGYUFLQWxrWTRTcElBVG4yTi1VWmtfT0xscFdFZWM0ZDFNbHNnVGR0ZkMzNmR5Mk5vZ1BKZw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPY2E5d3VNeXlYTVEtcHhOVjBIenN6WW9ESFUzTVJuS0J6eEFoTk9fMFpJc0t4SXc5a2FvVG9POGwyNkI3MkRsUTF5YnZnZjRuS1Iwbjd1cVdiT1dTNzJ6Vlg5VFkwU2pzZElZdU5nd21Pd19vY1J5TXFoUUJGWHZpYnhmNEE4WVBRNERpTE5hZkZlN3J6STJ1MzQ3alk5VUwwal9fcU1GRzROSGhRalhNSG5PSkNhcGVvaWhhampUeXZIT1A4?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxOTE9yNzdpQUg3X3dMM3A4Q2R1cVRLMkpVdHV6YUl6eVpTVFRicnNtcTFNSk5XdmNVWVFBek5CMGZVNG1oZG5rQ0E0enpkYXlfVWFuRXpaN1g5eTFFX1pBYUNSai0yeGxMTWdwZ2lfX25JR2ZxOGhab0NiMVItNURDX29CWUZNa296RmpjZFhhMXdSeWR2WEMtSHJtbnJxSnl4Z2trNVhaa3l3VE5CQnBEV0ZFb0pRNUZmakowRWJpUVBxMFN2aEFEN1pMVQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOeEVZdVd2dDVoTFUyZ19TeTh2RTZIcDhoX3BrNWkxajdVYUZVdWs0TnhFSGhCLTBMQ3M4NXNKNnpfWnJFak43MmpHRnZneUJzLWhvYTlvUzNMVFBqQ2t5QlUtSlN6NG9RSVJqM09PZTd3YXF6TVI0VG42b29KSXZEZHZyRndRTGhkUlpYemtGd3RldWxWc3R1ajVXM1VfTW5WSXZVRmFNMkxsekc0d0E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOZXpMV25WX0x3cFlncVVUWXdkX0pSbk1KcWpobU1xaTZpd2I4M2QxSlkyU0FBMUNqZU9aU0JwVjRzUWpOSkVZdk5HZW43UHlBUm80SDRVaERReEtmOUpXUjY0NHE3d293NmtTN2hCX3FNVncwb1d3NV9xajZEanZ6TTRFWDVaOTBNb0otQ1BUaUYwbkp1aXR3Zy1UTExiTEs1SEJjRjdkeUx0SVBUVkwtRVcxMXI0V2pidmpjMkRHd1lzUFJNTGhueU51a3BpMFRyS1E?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnVJZGRTNVotSUhKcjZBVEJjbXFLeXlUSHMwMmZhZXpJS1FUUUlLaVJvMld2TGJhSFhYYzVmVHZwOEp5bHJCNzFrWW12NzFoUmNVLWEyX1dJU0pMUkJxTmhLM2F5MjFoUElaelF3NjZmS2VFa1NCYU9rY3NUM1BKZkRYeEhjbUFHMU0zNmhxZ0tEUk9KblphSXRPN0t4VTJnbGlveTdpNHNEaVZLUzdMY2drUjJRRFU?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOUndHUkZtNjhZMXVOZFM5MlhzNW1neXIxa3BqSnExZ0U2TUstS1V4SE5Pd015VjVGSFdTS0pPd2x5dWdRNmtaZmYxd0dhcDhWeks4ejNKOWJDQkpQNU9vTXlHQVNucUV4ajE0bm9mXzVEcDlzNlQ5OGhld2FwN3pUVUlSa0pxSHA4T1FiNkM0Sk5uWlQzWkE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQV1BPRndfZnQ5d1dieVgyMS1YX0Y5RVRIUjYzNGl1c1RXSWJqNXdneFFnTFEteXRLNklQeC13LW5vM1gyTG5wd1RvSXJ6YjByUmo2eEVFZkoyTy1WWlVvOWxuU3Q2YnNjUmJXbHlNcE0xeXdfdm9MalZzbFF1V2VKNEs0MmNOSE00Vk11WDh3?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTE94LXkzR3dmX1lQRU5QWXdNY3dtMXliSHBjdXhMdVZ2RlNua0k5Ymh4MkdZUnFDUTByeVFSNFJudVlFUF9WZWpkVFhLa3c0WU9LM2hjVlVHZGJwN1FDckdMTTFFRVcwWXdIVEEwTHJXN3k?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPR05oSzZjU0NqZnBKMlVKWTUxbV9NbDY1NmxpZUlKRGlBYUc3TXc4RjJiT3doemk4VC1hMW9LV1FJbllDZEc2VXpaR0liNVZMZ2pzeFU1cDZQcTZ5YlUwMTNBU1JVa1hZSnZpSVlhMFphUWZqb1QyakJFNlZCNjVyR1M0emIxRXkyeEJsaQ?oc=5
- https://news.google.com/rss/articles/CBMid0FVX3lxTFBlTngtdFdGNWpJU0tRNzFNR0F4TVNSWW5kZ2xZb216aHlDWlhFbHB2UTJHZ0RVb3J1dUM3bVhNOXhZOWF6dHdIUUdXOHhqd2Ruc0NfcFFYeV8xelVZNmR1UWFHZmQtU0dkUnMwZmh6SHpyZTRZSnJr?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQcWpER281TWJOeGFzZV8tcmJDOVRpUjhDTFBnVjRUcUpyX19PV0VsMzFqQU8tZHVEcGlxOUduT3doQ283Z0dza1dRRTBPN05ZV2REOFZibWptUGVtYzQ5SDVva20tVmR1ck16UWRaMmRtRjlnY1U5Z2d5U005MHRQRXNhS1ZUS0RERVFZLWExcnd2UEszYVFFWXk0MHpaVklnbkNqaDNQTy0tNXppc0g2VV9MMmJSZ0dDOF82ZUtfcmlhSFdUd2FOS05ndkl2a0hMOTNYWlFFWWhBZw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNQTR5dlR6Mlg1VG5rZl9ycURFc25BOFQ3NzhuWTlUa0RuQ3Zsd1hfOFFqVVFXU3Vwc2NFRldzRUtuQzVjZzByclpOOW9MeW56aWdaMWU0ZnlZOW1GcGtfVHV0UzllQlZnaHBVZXZ0ajhuYVctdnIyaGwtMHpfTmFsa1R6OC0zM3R5ZW1ad0VUTkFRSVFjQzJweFBnM09DbzFMejFOQ1VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
