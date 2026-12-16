# NSE Swing Scanner Report

Report date: 2026-12-16
Run time: 2026-12-16 12:47 IST
Universe intended: Nifty 50
Universe source: Fallback test universe; official Nifty 50 CSV fetch failed: Remote end closed connection without response
Stocks verified: 10
Market condition: Selective swing environment
Data confidence: Medium
Report status: Technical MVP / Data-limited

## Benchmark Context
- Nifty close: 25754.85
- Nifty return: -0.68%
- Nifty EMA20: 25572.87
- Nifty EMA50: 24831.92
- Note: Market condition is based only on Nifty price/EMA context. Breadth and sector data are not included in this MVP.

## Scan Funnel
- Stocks with verified OHLC: 10
- Stocks with computed EMA/RSI/ATR: 10
- Passed technical filter: 6
- Passed momentum filter: 4
- Passed volume filter: 0
- Passed relative strength filter: 4
- Passed risk-reward filter: 3
- Final qualified candidates: 0

## Executive Summary
No clean qualified swing-trading candidate found today under the defined MVP rules.
The system did not force recommendations. Watchlist names are not buy calls.

## Final Qualified Candidates

No clean qualified swing-trading candidate found today under the defined rules.

## Watchlist / Manual Review Only

### Larsen & Toubro (LT.NS)
- Score: 80/100
- Close: 4351.4
- Setup type: Breakout / momentum continuation
- RSI14: 68.93
- Volume vs AvgVol20: 2479719 vs 1683829
- Relative strength vs Nifty: 2.8%
- Nearest support: 4080.0
- Nearest resistance: 4270.0
- Stop-loss: 4251.97
- Target 1: 4550.26
- Risk-reward: 2.0

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: Yes

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### HDFC Bank (HDFCBANK.NS)
- Score: 65/100
- Close: 871.4
- Setup type: Trend watchlist / below resistance
- RSI14: 55.1
- Volume vs AvgVol20: 7635827 vs 32794562
- Relative strength vs Nifty: 0.36%
- Nearest support: 804.2
- Nearest resistance: 886.3
- Stop-loss: 848.46
- Target 1: 886.3
- Risk-reward: 0.65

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
- Close: 1641.5
- Setup type: Trend watchlist / below resistance
- RSI14: 55.73
- Volume vs AvgVol20: 3699384 vs 13324117
- Relative strength vs Nifty: -0.88%
- Nearest support: 1578.8
- Nearest resistance: 1685.1
- Stop-loss: 1591.83
- Target 1: 1685.1
- Risk-reward: 0.88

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

### ITC (ITC.NS)
- Score: 50/100
- Close: 298.95
- Setup type: Trend watchlist / below resistance
- RSI14: 40.12
- Volume vs AvgVol20: 4995244 vs 16595317
- Relative strength vs Nifty: 0.63%
- Nearest support: 288.8
- Nearest resistance: 313.05
- Stop-loss: 290.99
- Target 1: 313.05
- Risk-reward: 1.77

Pass/Fail:
- Technical pass: Yes
- Momentum pass: No
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Momentum failed: RSI is outside preferred 55-70 range.
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Momentum caution: RSI is not strong enough for a clean swing setup.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### Axis Bank (AXISBANK.NS)
- Score: 50/100
- Close: 1441.0
- Setup type: Trend watchlist / below resistance
- RSI14: 57.53
- Volume vs AvgVol20: 3416350 vs 7674590
- Relative strength vs Nifty: -0.78%
- Nearest support: 1345.4
- Nearest resistance: 1481.0
- Stop-loss: 1395.23
- Target 1: 1481.0
- Risk-reward: 0.87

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
- Tata Consultancy Services (TCS.NS): Score 35/100. Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- Infosys (INFY.NS): Score 15/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.
- State Bank of India (SBIN.NS): Score 10/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- Reliance Industries (RELIANCE.NS): Score 0/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

## Full Scan Table

| Symbol | Close | Score | Tech | RSI | Vol | RS vs Nifty | RR | Qualified |
|---|---:|---:|---|---|---|---:|---:|---|
| LT.NS | 4351.4 | 80 | Yes | Yes | No | 2.8% | 2.0 | No |
| HDFCBANK.NS | 871.4 | 65 | Yes | Yes | No | 0.36% | 0.65 | No |
| ICICIBANK.NS | 1641.5 | 50 | Yes | Yes | No | -0.88% | 0.88 | No |
| ITC.NS | 298.95 | 50 | Yes | No | No | 0.63% | 1.77 | No |
| AXISBANK.NS | 1441.0 | 50 | Yes | Yes | No | -0.78% | 0.87 | No |
| BHARTIARTL.NS | 2015.5 | 40 | No | No | No | 0.4% | 4.52 | No |
| TCS.NS | 2577.0 | 35 | Yes | No | No | -1.34% | 1.44 | No |
| INFY.NS | 1119.9 | 15 | No | No | No | -3.12% | 2.99 | No |
| SBIN.NS | 1078.0 | 10 | No | No | No | -3.02% | 0 | No |
| RELIANCE.NS | 1248.6 | 0 | No | No | No | -1.08% | 0 | No |

## Data Limitations
- This MVP uses free public data through yfinance.
- Delivery percentage, official NSE bhavcopy, fundamentals, sector trend, market breadth, and news checks are not included yet.
- Relative strength is based only on one-day stock return versus one-day Nifty return.
- Support/resistance is approximated using the previous 20 trading days.
- Use this report for research only.

This is a swing-trading research shortlist, not a guaranteed buy/sell recommendation. Use manual confirmation, position sizing, and stop-loss discipline before taking any trade.