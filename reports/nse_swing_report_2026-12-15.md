# NSE Swing Scanner Report

Report date: 2026-12-15
Run time: 2026-12-15 16:19 IST
Universe intended: Nifty 50
Universe source: Fallback test universe; official Nifty 50 CSV fetch failed: Remote end closed connection without response
Stocks verified: 10
Market condition: Selective swing environment
Data confidence: Medium
Report status: Technical MVP / Data-limited

## Benchmark Context
- Nifty close: 25900.6
- Nifty return: -0.12%
- Nifty EMA20: 25586.76
- Nifty EMA50: 24837.64
- Note: Market condition is based only on Nifty price/EMA context. Breadth and sector data are not included in this MVP.

## Scan Funnel
- Stocks with verified OHLC: 10
- Stocks with computed EMA/RSI/ATR: 10
- Passed technical filter: 7
- Passed momentum filter: 6
- Passed volume filter: 1
- Passed relative strength filter: 5
- Passed risk-reward filter: 3
- Final qualified candidates: 1

## Executive Summary
1 stock(s) passed all MVP technical filters. These are research candidates only and still require manual chart, delivery, news, and event-risk confirmation.

## Final Qualified Candidates

### Larsen & Toubro (LT.NS)
- Setup type: Breakout / momentum continuation
- Close: 4261.0
- Buy zone: Near 4261.0 only after price confirmation
- Stop-loss: 4166.06
- Target 1: 4450.88
- Risk-reward: 2.0
- Score: 100/100

Evidence:
- EMA20: 4133.24, EMA50: 4040.58, EMA200: 3981.88
- RSI14: 60.24
- Volume: 3247560, AvgVol20: 1659019
- Relative strength vs Nifty: 2.17%

IQ200 Red-Team Review:
- No major technical objection found in MVP filters, but manual chart/news confirmation is still required.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

## Watchlist / Manual Review Only

### Tata Consultancy Services (TCS.NS)
- Score: 65/100
- Close: 2630.0
- Setup type: Trend watchlist / below resistance
- RSI14: 58.6
- Volume vs AvgVol20: 3257335 vs 3796329
- Relative strength vs Nifty: 0.71%
- Nearest support: 2317.0
- Nearest resistance: 2743.0
- Stop-loss: 2508.05
- Target 1: 2743.0
- Risk-reward: 0.93

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### HDFC Bank (HDFCBANK.NS)
- Score: 65/100
- Close: 874.2
- Setup type: Trend watchlist / below resistance
- RSI14: 63.31
- Volume vs AvgVol20: 33692840 vs 34229413
- Relative strength vs Nifty: 0.03%
- Nearest support: 802.4
- Nearest resistance: 879.9
- Stop-loss: 849.33
- Target 1: 879.9
- Risk-reward: 0.23

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### Axis Bank (AXISBANK.NS)
- Score: 65/100
- Close: 1462.3
- Setup type: Trend watchlist / below resistance
- RSI14: 60.64
- Volume vs AvgVol20: 5231914 vs 7865973
- Relative strength vs Nifty: 0.08%
- Nearest support: 1333.1
- Nearest resistance: 1481.0
- Stop-loss: 1414.39
- Target 1: 1481.0
- Risk-reward: 0.39

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### ICICI Bank (ICICIBANK.NS)
- Score: 50/100
- Close: 1667.5
- Setup type: Trend watchlist / below resistance
- RSI14: 55.11
- Volume vs AvgVol20: 14170353 vs 13932908
- Relative strength vs Nifty: -0.53%
- Nearest support: 1577.0
- Nearest resistance: 1685.1
- Stop-loss: 1615.6
- Target 1: 1685.1
- Risk-reward: 0.34

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: No
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Relative strength failed: stock did not outperform Nifty.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Relative strength concern: the stock is not clearly outperforming Nifty.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

## Rejected Stocks
- Bharti Airtel (BHARTIARTL.NS): Score 40/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.
- State Bank of India (SBIN.NS): Score 35/100. Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- ITC (ITC.NS): Score 35/100. Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- Reliance Industries (RELIANCE.NS): Score 15/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.
- Infosys (INFY.NS): Score 15/100. Technical trend failed: price/EMA structure is not clean.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

## Full Scan Table

| Symbol | Close | Score | Tech | RSI | Vol | RS vs Nifty | RR | Qualified |
|---|---:|---:|---|---|---|---:|---:|---|
| LT.NS | 4261.0 | 100 | Yes | Yes | Yes | 2.17% | 2.0 | Yes |
| TCS.NS | 2630.0 | 65 | Yes | Yes | No | 0.71% | 0.93 | No |
| HDFCBANK.NS | 874.2 | 65 | Yes | Yes | No | 0.03% | 0.23 | No |
| AXISBANK.NS | 1462.3 | 65 | Yes | Yes | No | 0.08% | 0.39 | No |
| ICICIBANK.NS | 1667.5 | 50 | Yes | Yes | No | -0.53% | 0.34 | No |
| BHARTIARTL.NS | 2021.2 | 40 | No | No | No | 0.36% | 3.75 | No |
| SBIN.NS | 1119.4 | 35 | Yes | No | No | -0.56% | 1.9 | No |
| ITC.NS | 299.1 | 35 | Yes | No | No | -0.38% | 1.71 | No |
| RELIANCE.NS | 1271.0 | 15 | No | No | No | -0.87% | 65.35 | No |
| INFY.NS | 1164.1 | 15 | No | Yes | No | -1.99% | 1.82 | No |

## Data Limitations
- This MVP uses free public data through yfinance.
- Delivery percentage, official NSE bhavcopy, fundamentals, sector trend, market breadth, and news checks are not included yet.
- Relative strength is based only on one-day stock return versus one-day Nifty return.
- Support/resistance is approximated using the previous 20 trading days.
- Use this report for research only.

This is a swing-trading research shortlist, not a guaranteed buy/sell recommendation. Use manual confirmation, position sizing, and stop-loss discipline before taking any trade.