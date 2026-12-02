# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T19:58:43.318016+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 1, 'ai': 16, 'unknown': 1, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 16 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1332.5000 |
| Return 1D (%) | 1.2438 |
| Return 1W (%) | -0.2665 |
| Return 1M (%) | -14.9052 |
| Return YTD (%) | 25.3124 |
| Return 1Y (%) | 23.2243 |
| Annualized volatility (%) | 49.9256 |
| Beta vs SPY | 2.2207 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6685 |
| Downside deviation (rf=0, %) | 33.9238 |
| Sortino (rf=0) | 0.9838 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6679 |
| Tracking error vs SPY (%) | 41.4309 |
| P/E (trailing) | 32.51 |
| P/B | 1134.41 |
| EV/EBITDA | 1752.01 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.84 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1587.7594 |
| Close vs MA50 (%) | -16.0767 |
| MA200 | 1595.2441 |
| Close vs MA200 (%) | -16.4705 |
| RSI (14, Wilder) | 39.6073 |
| MACD (12,26) | -76.6669 |
| MACD signal (9) | -75.5704 |
| MACD histogram | -1.0964 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1332.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2438 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2665 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -14.9052 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.3124 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.2243 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 49.9256 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9238 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9838 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6679 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.4309 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2207 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6685 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.8387 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 32.5089 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.6073 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0964 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.0767 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.4705 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML (ASML) Sees Strong Demand Visibility Through 2028 as AI Drives Chip Investment
- Summary: ASML forecasts robust demand through 2028 driven by AI chip investment.
- Date: 2026-11-30 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5>

### ASML takes advantage of memory crunch as EUV tools remain critical: JPM
- Summary: JPMorgan highlights ASML's advantage in memory chip demand, citing EUV tools as critical, boosting investor confidence.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5>

### JPMorgan Calls ASML Its Top European Tech Pick, Sees 76% Upside to €2,100 Target
- Summary: JPMorgan names ASML top pick, projecting 76% upside to €2,100, signaling strong growth expectations.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5>

### Bernstein Remains a Buy on ASML Holding NV (0QB8)
- Summary: Bernstein maintains buy rating on ASML, reinforcing positive outlook for the company.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPalpjRjJuOTE4NW9MRnBUUTFZWTNad3ljcmtVQWp2Wm5sY3RocUR6Y2lvd1QyZDFhY0YycWdnc252RElLV0lTdjhfZDRXY211aVRXQmpub1p4eC1Tc0RIYzBNdVVGdDVTTno4UFhJYlNSSUpZMGNTUXY3SEF4X0dLU3pIanVqQTEyZVlxWElhU2JFS2pBWk5hV3hnY0FzdV95emh2ekQ1cF80aXZBVnBqa1NnRERKYldHNDVOVC1JVkZ2em5wVmx2OG9qci0?oc=5>

### ASML Stocks Edge Higher 0.07% as Dutch Government Pushes Back on U.S. Export Curbs
- Summary: ASML shares rise modestly after Dutch government opposes U.S. export restrictions, easing regulatory concerns.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQTFhFb1pidFA2RFliMVJQN1RfaGFMQWtFS09qd3BCOUMwcUVIZy1kbTA3eEtQakVYeTQwTEliMkFUeEszQnY5dkpCUHpxSFFtNXVpdklEbzN5NkxsNUk0N3ZCeXlCbzJPLVJNZ1BVSlpPQndzSEtLbmwtclVPeFY2b2pjc2l3UUwzMnlRbkFFdXBYOGFOMmplcV85MWFaLXdtVVBvbkludWhDWG4wckhRSXBfNktFOTVIbU1CZUhWdmlTZHFnUWlpd25IbTN2UWZkcVBDbTlfMA?oc=5>

### ASML Holding N.V. : Bernstein reaffirms its Buy rating
- Summary: Bernstein maintains a Buy rating for ASML, supporting its valuation and investor confidence.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNVGdTY2ZCV0IxNC1OQzZiWFRfRmlFckRYdkFtemlJRS1KYUhLSjhZYUhjRWNTSEtnN0dZcDc5NExyVzE3bUd0TlU2UmI3Sy1GXzYtcXRibF8yM0V6TXFnenJuZFljMC1QenVYTkRHdExxSHBQZURyWjI0WlE5U3NaS1AycHZ2OVJBX0wtNkFsbFp3RXpXU2JQR1JnQ0lsdjA5RjJPYzBVZw?oc=5>

## HEADWINDS

### ASML’s 2028 Sales Face 10% Cut Under Match Act, JPMorgan Says
- Summary: JPMorgan predicts a 10% sales cut for ASML in 2028.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5>

### JPMorgan: ASML's revenue could fall by 10% in 2028 due to U.S. restrictions on China
- Summary: JPMorgan projects a 10% revenue decline for ASML in 2028 because of U.S. restrictions on China, indicating a significant downside risk.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQZE4zb1JuSmQydWY2OFVvYlRKTDRxQkhhdTlVREUwOEhKSTRiUldmYURybkROeWxkYWNGZnVKREplQVRBRThjeGdZal9vNlBuQTd5YlFOMTY1T01GQVVPdFN2R1drZ3NrblFjaVlIdkFnMlk5c0t5YmVjVHZVUHNIZFBwakVGNWxjRmV0WVhGZW54LUpoZWJBQ2cxN1FoOGtfSW9Nc3BiWQ?oc=5>

## CATALYSTS

### ASML reports transactions under its current share buyback program
- Summary: ASML reports transactions under its current share buyback program
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNVXRoZy1xNzg1X2RYLUtjS3dwSkpBYVBGRzZicHBGSHVOX1dZcVpjSzMxa1BmbDc4OEhSYmt6Z2NuOWYtRlRwXzE2LTU1aXR4aTJFbWVfRDNYOThKdFFQNVNRM2NIT2N5cEJkUVphbEFSUjlaUDdPUnR4THQwcFU5eU1mT3pYckROdmNJVllmLVBhdw?oc=5>

### New Buy Rating for ASML Holding NV (0QB8), the Technology Giant
- Summary: Positive analyst rating for ASML.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5>

### ASML Could Lose 10% of Projected 2028 Revenue Under New U.S. Export Curbs, JPMorgan Warns
- Summary: Revenue loss warning due to export curbs.
- Date: 2026-11-30 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOaXAweHRWMjcxSUd1YThXZzlyOTYwelhTejQxM2FwelZGODhWaXZmcUVITUR5ZFpmX1NFbE4zUVc2U3BpZE1abzFIM080N0RKNTlDTVFwRXExbFhzWERwNUhaRFhOQUZDaGRRSTBnS3hIdXhjaGN3ZG9pLTZfb2pxMEdRZzlfemJHQXdNZzFWOFdlRHZWemdLQg?oc=5>

### JPMorgan: ASML's 2028 Sales Could Fall 10% If MATCH Act Becomes Law
- Summary: JPMorgan warns ASML’s 2028 sales could drop 10% if the MATCH Act is enacted.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE1iSGl4WGt2d1paMVJ2cEpGcEZQYkdIam9rRy12eVpBWW5lQXUwQW5SWHlVZk9mMV9QTHhueUljbmVyekJqaUtmSlN2WGx6TWw0QlpTQVF4d3RKVVF6WjdiMHlfV3dFbmdHWW0wMW1NWkJ0TWpZdUE?oc=5>

### Is ASML Holding (ENXTAM:ASML) Undervalued On Lifted Guidance And A Full 2027 Book?
- Summary: Analyst question on whether ASML is undervalued given its 2027 guidance and full book.
- Date: 2026-12-01 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxPenFNNjlKVHdhUkZKc0lIVzJpdldZQllscUNQS0czM0t0Ym5aWUpQMGVudHRkWko3c0FRY0F2TGNjUjRVNGhUY3ZQazR5U1d0RG5rc21oYm14endzMXhheWVzaHVJU3phLUg4M21zYXVGM2VmR3E1dTF0TGFwYzdNUTlJaDFGbmRvVjktZERHTGczZ2w2Q081bUdMU0szMzFXQ0g3NTloTDdiZ3p3dHQ1Sm80RE1KeU1jcUlXZnJUQ1FVRTdkZHhXdkhuSlNmZDZubnlNRUtKVFTSAd4BQVVfeXFMTjZxSjF0RmNDNkNOZXRFODVPUlFrTGJfNTE3LWJKMDVncVd4TmRheHpMdERxR2JXajhaZDBnYkJQQVRKTEN0enlSSmRneWVBckFJQ0UyVEhMX1YxTl93dXlkU3R6Z3p1QWhqcEpHV1pnbDN0TG9oaFZ3TmFLbmppX3hjbjEtX243czhLY05UMlVFZWRhZ3hsTzJzRDZqLTdISHFLaFJwT2QzRDBfdmRiWVcwTWplVGpXcDFuX0Y1TXNuTVA1TkFmUW5IV0FGWUxoS2tfSFFrODhCNWtwWndR?oc=5>

### Avoiding Lag: Real-Time Signals in (ASML) Movement
- Summary: Discussion of real-time signals influencing ASML’s market movement.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPZVNzVzVORUFHOUtJYThzRDRNcVJqbDZkRUIxaGFYV2g5dDQtc1U2dXFDVnVGNXBDUTNmazRFOGlCS09zVmdYcHVPU3VqdlRnNGY1aWY4LUphMzdGZE9TZndyRTBQM1BxclZVaE5jR2h1SktRZW5LRS1CMlcyNHFyQ0w4cEs2aVNaNXIyZG0xNFNpQkFKLUlBZnhPRi1NN3JnVV9NU1NKSWxHNlVyWURfQnNKUVQxeTJndk1ySlNzZnFfVF95dFFj?oc=5>

### ASML’s 2028 sales face 10% cut under match act, JPMorgan says
- Summary: JPMorgan states ASML’s 2028 sales could be cut 10% if MATCH Act passes.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTFBESmRwQ01HekR2TWxCOWVrWVRXZk8tRkVxdkJQTnk5RUNEWlp6TEJhd2liT09QaTNQaFBUbkhueURMQjdCZHh0Q3VqTFR3NHdQ?oc=5>

## RISKS

### ASML: The Company's Monopoly Is Under Threat (NASDAQ:ASML)
- Summary: Potential threat to ASML's monopoly status.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5>

### ASML's Revenue Likely to Fall Due to the MATCH Act: Reason to Worry?
- Summary: Revenue decline risk from MATCH Act.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQSmF4Tkd1ZEU4LTZVMFBickEzWTV0YmlHakVUNHVHc0ZyNTZ3RTI0d2VMQkFZbVZ3LWFkTS1uaWhsMDF5dWtGS0VORTRXNmZfOTRTSEk1b1hvYlo1SmtMSzFWbHJncHVqSnV1Tno3UERzWG1WN0tqSnQ2dGJzQ3Uwd0lpUDFpWTNKR1lwWk1zZXltM0Y5cnZIeTVrQlQ4dGZmRTNUa2lvVWlPZlV2U2Rod1ZoVW1JZS1tTkFKRkV2WQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **32.51** | **1,134.41** | **1,752.01** | **55.20** | **509,198,499,840.00 USD** | **23.22** |
| AMAT | 25.49 | 10.18 | 22.75 | 53.10 | 266,005,921,792.00 USD | 36.34 |
| LRCX | 30.07 | 18.12 | 25.21 | 54.40 | 252,032,729,088.00 USD | 34.44 |
| KLAC | 37.25 | 29.70 | 30.42 | 28.90 | 193,672,331,264.00 USD | 32.61 |

Peers fetched as_of: 2026-12-01; ASML reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPalpjRjJuOTE4NW9MRnBUUTFZWTNad3ljcmtVQWp2Wm5sY3RocUR6Y2lvd1QyZDFhY0YycWdnc252RElLV0lTdjhfZDRXY211aVRXQmpub1p4eC1Tc0RIYzBNdVVGdDVTTno4UFhJYlNSSUpZMGNTUXY3SEF4X0dLU3pIanVqQTEyZVlxWElhU2JFS2pBWk5hV3hnY0FzdV95emh2ekQ1cF80aXZBVnBqa1NnRERKYldHNDVOVC1JVkZ2em5wVmx2OG9qci0?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQTFhFb1pidFA2RFliMVJQN1RfaGFMQWtFS09qd3BCOUMwcUVIZy1kbTA3eEtQakVYeTQwTEliMkFUeEszQnY5dkpCUHpxSFFtNXVpdklEbzN5NkxsNUk0N3ZCeXlCbzJPLVJNZ1BVSlpPQndzSEtLbmwtclVPeFY2b2pjc2l3UUwzMnlRbkFFdXBYOGFOMmplcV85MWFaLXdtVVBvbkludWhDWG4wckhRSXBfNktFOTVIbU1CZUhWdmlTZHFnUWlpd25IbTN2UWZkcVBDbTlfMA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNVGdTY2ZCV0IxNC1OQzZiWFRfRmlFckRYdkFtemlJRS1KYUhLSjhZYUhjRWNTSEtnN0dZcDc5NExyVzE3bUd0TlU2UmI3Sy1GXzYtcXRibF8yM0V6TXFnenJuZFljMC1QenVYTkRHdExxSHBQZURyWjI0WlE5U3NaS1AycHZ2OVJBX0wtNkFsbFp3RXpXU2JQR1JnQ0lsdjA5RjJPYzBVZw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZE4zb1JuSmQydWY2OFVvYlRKTDRxQkhhdTlVREUwOEhKSTRiUldmYURybkROeWxkYWNGZnVKREplQVRBRThjeGdZal9vNlBuQTd5YlFOMTY1T01GQVVPdFN2R1drZ3NrblFjaVlIdkFnMlk5c0t5YmVjVHZVUHNIZFBwakVGNWxjRmV0WVhGZW54LUpoZWJBQ2cxN1FoOGtfSW9Nc3BiWQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNVXRoZy1xNzg1X2RYLUtjS3dwSkpBYVBGRzZicHBGSHVOX1dZcVpjSzMxa1BmbDc4OEhSYmt6Z2NuOWYtRlRwXzE2LTU1aXR4aTJFbWVfRDNYOThKdFFQNVNRM2NIT2N5cEJkUVphbEFSUjlaUDdPUnR4THQwcFU5eU1mT3pYckROdmNJVllmLVBhdw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOaXAweHRWMjcxSUd1YThXZzlyOTYwelhTejQxM2FwelZGODhWaXZmcUVITUR5ZFpmX1NFbE4zUVc2U3BpZE1abzFIM080N0RKNTlDTVFwRXExbFhzWERwNUhaRFhOQUZDaGRRSTBnS3hIdXhjaGN3ZG9pLTZfb2pxMEdRZzlfemJHQXdNZzFWOFdlRHZWemdLQg?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1iSGl4WGt2d1paMVJ2cEpGcEZQYkdIam9rRy12eVpBWW5lQXUwQW5SWHlVZk9mMV9QTHhueUljbmVyekJqaUtmSlN2WGx6TWw0QlpTQVF4d3RKVVF6WjdiMHlfV3dFbmdHWW0wMW1NWkJ0TWpZdUE?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxPenFNNjlKVHdhUkZKc0lIVzJpdldZQllscUNQS0czM0t0Ym5aWUpQMGVudHRkWko3c0FRY0F2TGNjUjRVNGhUY3ZQazR5U1d0RG5rc21oYm14endzMXhheWVzaHVJU3phLUg4M21zYXVGM2VmR3E1dTF0TGFwYzdNUTlJaDFGbmRvVjktZERHTGczZ2w2Q081bUdMU0szMzFXQ0g3NTloTDdiZ3p3dHQ1Sm80RE1KeU1jcUlXZnJUQ1FVRTdkZHhXdkhuSlNmZDZubnlNRUtKVFTSAd4BQVVfeXFMTjZxSjF0RmNDNkNOZXRFODVPUlFrTGJfNTE3LWJKMDVncVd4TmRheHpMdERxR2JXajhaZDBnYkJQQVRKTEN0enlSSmRneWVBckFJQ0UyVEhMX1YxTl93dXlkU3R6Z3p1QWhqcEpHV1pnbDN0TG9oaFZ3TmFLbmppX3hjbjEtX243czhLY05UMlVFZWRhZ3hsTzJzRDZqLTdISHFLaFJwT2QzRDBfdmRiWVcwTWplVGpXcDFuX0Y1TXNuTVA1TkFmUW5IV0FGWUxoS2tfSFFrODhCNWtwWndR?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPZVNzVzVORUFHOUtJYThzRDRNcVJqbDZkRUIxaGFYV2g5dDQtc1U2dXFDVnVGNXBDUTNmazRFOGlCS09zVmdYcHVPU3VqdlRnNGY1aWY4LUphMzdGZE9TZndyRTBQM1BxclZVaE5jR2h1SktRZW5LRS1CMlcyNHFyQ0w4cEs2aVNaNXIyZG0xNFNpQkFKLUlBZnhPRi1NN3JnVV9NU1NKSWxHNlVyWURfQnNKUVQxeTJndk1ySlNzZnFfVF95dFFj?oc=5
- https://news.google.com/rss/articles/CBMiUEFVX3lxTFBESmRwQ01HekR2TWxCOWVrWVRXZk8tRkVxdkJQTnk5RUNEWlp6TEJhd2liT09QaTNQaFBUbkhueURMQjdCZHh0Q3VqTFR3NHdQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQSmF4Tkd1ZEU4LTZVMFBickEzWTV0YmlHakVUNHVHc0ZyNTZ3RTI0d2VMQkFZbVZ3LWFkTS1uaWhsMDF5dWtGS0VORTRXNmZfOTRTSEk1b1hvYlo1SmtMSzFWbHJncHVqSnV1Tno3UERzWG1WN0tqSnQ2dGJzQ3Uwd0lpUDFpWTNKR1lwWk1zZXltM0Y5cnZIeTVrQlQ4dGZmRTNUa2lvVWlPZlV2U2Rod1ZoVW1JZS1tTkFKRkV2WQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
