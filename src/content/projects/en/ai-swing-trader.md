---
title: AI US & Taiwan Stock Trading Bots
summary: Eight bots trade US and Taiwan stocks (a main swing bot, a short-term bot and two control groups per market). Each year a Walk-Forward process picks the strategy from backtests, and six overfitting checks test the result. Claude weighs congressional trades, Trump's posts, Reddit buzz and news before buying. Everything runs daily on GitHub Actions, each closed trade gets a post-mortem, and results go to a Bloomberg-terminal-style dashboard.
date: 2026-11-19
tags: [Python, pandas, yfinance, AI, Claude, GitHub Actions, Cloudflare Pages, Backtesting, Taiwan Stocks]
category: Automated Trading
status: in-progress
group: side
featured: false
draft: false
cover: /projects/ai-swing-trader/cover.webp
images: [/projects/ai-swing-trader/1.webp, /projects/ai-swing-trader/2.webp, /projects/ai-swing-trader/3.webp, /projects/ai-swing-trader/4.webp, /projects/ai-swing-trader/5.webp]
demo: https://ai-trader-3xr.pages.dev/public/
---

## Goal

A trading bot that explains and reviews itself: every trade records why it was made, and every win or loss gets a post-mortem. To show whether the AI actually helps, control groups run the same rules with and without Claude. All bots run on paper accounts for a one-month trial.

## Eight bots

Each bot has its own independent paper capital.

| Market | Bot | How it works | Capital |
| --- | --- | --- | --- |
| 🇺🇸 US | Main swing | Yearly strategy + insider/sentiment signals + Claude; real orders on Alpaca paper | $300 |
| 🇺🇸 US | Short-term | Holds at most 3 days + Claude | $300 |
| 🇺🇸 US | Control A | Same strategy and candidates as main, no Claude | $300 |
| 🇺🇸 US | Control B | Buys SPY on day one and holds | $300 |
| 🇹🇼 Taiwan | Main / short-term / Control A / Control B (0050) | Same setup; universe is the top 30 of the Taiwan 50 plus 10 ETFs | NT$10,000 each |

All bots except the US main bot use shadow accounts that simulate fills from real daily bars. Taiwan bots follow real market rules: whole shares only, 0.1425% commission and 0.3% transaction tax on sells. A bot skips any stock it can't afford a full share of.

## Approach

- **Backtest engine**: a portfolio-level backtester with next-open fills, stop-losses, a kill switch, slippage, fees and whole-share handling. It covers 6 swing and 4 short-term strategies across several stock universes.
- **Walk-Forward selection**: at the start of each year, the bot picks the strategy × universe pair with the best Sharpe over the previous 3 years. Live selection uses exactly the same method as the backtest. If the pick's Sharpe is below 0.3, the bot opens no new positions.
- **Overfitting checks**: six checks per bot: Deflated Sharpe Ratio, PBO/CSCV, a Monte Carlo permutation test, Walk-Forward efficiency, a parameter-plateau test, plus block-bootstrap confidence intervals. The dashboard explains each one in plain language.
- **Signals**: Trump's Truth Social posts, congressional trading disclosures, Reddit buzz (ApeWisdom) and news, all from free sources.
- **AI decision**: Claude (via Claude Code CLI) decides buy or skip for each strategy candidate and records its reasoning. It can only pick from the candidates and never invents trades.
- **Risk**: max 30% per position, 3 positions, a -10% stop-loss and a -30% kill switch. Trading can be paused or resumed through Discord commands.
- **Post-mortems**: after each closed trade, Claude compares the stock with the market and decides whether stock selection, timing, the market or luck drove the result. A weekly report follows every Sunday, and suggested rule changes need my approval.
- **Automation**: GitHub Actions runs the US flow at 20:30 and the Taiwan flow at 16:00 (Taiwan time). A Discord bot posts each group to its own channel. The dashboard is on Cloudflare Pages with a US/Taiwan switch. The full version is password-protected, and the public page shows percentages only.

## Backtest results (2019–present, Walk-Forward)

| Bot | This year's pick | Return | Benchmark | Checks passed |
| --- | --- | --- | --- | --- |
| US main swing | Combined universe · RSI(2) mean reversion | +388% | SPY +241% | 3/6 |
| US short-term | Mega caps · three-down-days rebound | +358% | SPY +241% | 5/6 |
| Taiwan main swing | ETFs · momentum rotation | +244% | 0050 +585% | 4/6 |
| Taiwan short-term | ETFs · IBS reversal | -30% | 0050 +585% | 3/6, paused this year |

Both US bots beat the market, but some checks failed, so part of that edge may be luck. The Taiwan main bot trails simply holding 0050. The Taiwan short-term bot loses money after costs, so it automatically opens no new positions this year. The paper-trading period is the real test.

## Status

Paper trading started on 2026-11-11. The US main bot holds AMZN, HD and MRK, and no trades have closed yet. Screenshots show the live dashboard with data from 2026-11-18.

## Notes

> In progress. After a month of paper trading I'll add the real performance of all eight bots and how Claude compares with the rule-only control.
