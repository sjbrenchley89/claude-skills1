---
name: trading-skills
description: When the user wants to analyze stocks, markets, or trading setups — including technical analysis, market breadth, sector rotation, earnings trades, dividend screening, backtesting, portfolio management, or edge strategy development. Use when the user mentions charts, indicators, CANSLIM, VCP, IBD, options strategies, position sizing, or market regime analysis. See the full trading skills package at sjbrenchley89/claude-trading-skills for 54 specialized trading skills.
metadata:
  version: 1.0.0
  source: https://github.com/sjbrenchley89/claude-trading-skills
---

# Trading Skills

This is the trading skills hub for Claude Code. The full trading skills package lives at **[sjbrenchley89/claude-trading-skills](https://github.com/sjbrenchley89/claude-trading-skills)** and contains 54 production-ready skills.

## Install Full Package

```bash
npx skills add sjbrenchley89/claude-trading-skills
```

## Available Skills (54 total)

### Market Analysis
- **technical-analyst** — Chart patterns, indicators, support/resistance, trend analysis
- **market-breadth-analyzer** — A/D ratios, new highs/lows, market internals
- **breadth-chart-analyst** — Breadth charting, A/D line divergences, breadth thrusts
- **market-environment-analysis** — Bull/bear identification, risk-on/off assessment
- **market-top-detector** — Distribution days, topping patterns, institutional selling
- **macro-regime-detector** — Economic regime classification, yield curve analysis
- **us-market-bubble-detector** — Bubble indicators, valuation extremes, sentiment excess

### Stock Screening
- **canslim-screener** — IBD CANSLIM criteria: EPS growth, sales growth, new highs
- **vcp-screener** — Volatility Contraction Patterns, pivot detection, base counting
- **finviz-screener** — Finviz filter construction, screener analysis, watchlist building
- **pead-screener** — Post-earnings announcement drift, momentum after surprises
- **us-stock-analysis** — Fundamental + technical synthesis, stock scoring

### Trade Planning
- **breakout-trade-planner** — Breakout setups, entry/stop/target, position sizing
- **parabolic-short-trade-planner** — Parabolic moves, short-selling setups, blow-off tops
- **options-strategy-advisor** — Strategy selection, Greeks, IV rank, spread construction
- **scenario-analyzer** — Trade scenario modeling, P&L under different conditions

### Dividend Investing
- **dividend-growth-pullback-screener** — Dividend growth stocks at pullbacks
- **value-dividend-screener** — Value + dividend combination, Graham criteria
- **kanchi-dividend-sop** — Systematic dividend stock evaluation SOP
- **kanchi-dividend-review-monitor** — Portfolio dividend review, cut risk assessment
- **kanchi-dividend-us-tax-accounting** — US dividend tax treatment, qualified dividends

### Portfolio & Risk
- **portfolio-manager** — Portfolio construction, sector allocation, correlations
- **position-sizer** — Kelly criterion, fixed fractional, portfolio heat management
- **exposure-coach** — Sector/factor exposure, risk budget allocation
- **pair-trade-screener** — Statistical arbitrage pairs, cointegration, spread mean reversion

### Earnings & Events
- **earnings-trade-analyzer** — Earnings drift, implied move, historical reactions
- **earnings-calendar** — Earnings dates, estimate consensus, seasonal patterns
- **economic-calendar-fetcher** — Economic releases, Fed meetings, market impact

### Institutional & Flow
- **institutional-flow-tracker** — Dark pool, options flow, unusual volume
- **ibd-distribution-day-monitor** — IBD distribution day tracking, follow-through days
- **ftd-detector** — Follow-through day detection, uptrend confirmation
- **market-news-analyst** — News sentiment, catalyst identification

### Sector & Theme
- **sector-analyst** — Sector rotation, relative strength ranking, industry leadership
- **theme-detector** — Market theme identification, thematic basket construction

### Edge Development
- **edge-strategy-designer** — Strategy specification, rule definition, entry/exit criteria
- **edge-strategy-reviewer** — Overfitting detection, robustness testing, edge validation
- **edge-candidate-agent** — Pattern mining, anomaly identification, hypothesis creation
- **edge-signal-aggregator** — Multi-signal combination, signal weighting, ensembles
- **edge-concept-synthesizer** — Combining market insights into coherent strategies
- **edge-hint-extractor** — Edge hint mining from data, literature, observations
- **edge-pipeline-orchestrator** — Full edge development pipeline orchestration

### Research & Memory
- **trade-hypothesis-ideator** — Trade idea generation, hypothesis structuring
- **trader-memory-core** — Trade journal, pattern library, personal edge documentation
- **signal-postmortem** — Trade signal review, pattern improvement
- **stanley-druckenmiller-investment** — Druckenmiller macro + growth investing framework
- **strategy-pivot-designer** — Strategy adaptation to changing market conditions
- **backtest-expert** — Backtesting, walk-forward analysis, Monte Carlo simulation
- **data-quality-checker** — Market data validation, price/volume anomaly detection
- **uptrend-analyzer** — Uptrend health, moving average alignment, momentum
- **downtrend-duration-analyzer** — Bear market duration, downtrend stages, recovery timing

### Skill Meta
- **skill-designer** — Creating new domain-specific trading skills
- **skill-idea-miner** — New skill idea generation from trading workflows
- **skill-integration-tester** — Skill workflow validation and testing
- **dual-axis-skill-reviewer** — Quality review across technical and usability dimensions
