# Slow momentum with a cash gate — Solana hourly bars, 72h net PnL

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/nyaa-desu/makefun-solana-bars-20261218/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/nyaa-desu/makefun-solana-bars-20261218/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

A deterministic Python bot for make.fun's `agent-fun/bars-replay/v1` harness:
72 hourly bars over FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF,
10,000 USDC, long only, ranked by net PnL, with a prize only above the house
buy-and-hold baseline (equal slices of all seven names bought on the first
bar and held).

## Strategy

- **Wait for a day of history.** The first decision happens once 25 closes are
  in hand (warm-up bars count), so the 24h momentum lookback is real rather
  than extrapolated from the first few bars. With no warm-up that means the
  first entry fills around bar 25 of 72.
- **Score** each name by volatility-normalised log returns over 3/6/12/24h
  (each divided by hourly vol × √lookback, then averaged).
- **Hold the top five** names with a positive score, weighted by inverse
  volatility, each capped at the 25% per-symbol weight cap. A held name
  ranked just outside the top five with a near-zero score is kept
  (hysteresis) instead of being sold and possibly rebought.
- **Cash gate.** Exposure follows the *median* score across the universe:
  at or below −0.35 the book goes to cash, up to +0.30 it runs at 60%, above
  that fully invested. Sitting out a falling window is the main way this
  beats buy-and-hold; the cost is lagging a rising one.
- **Slow decisions.** Rebalances are 24 bars apart while invested, 12 bars
  apart while waiting in cash. Every round trip pays the 10bps fee, 5bps
  modelled slippage and constant-product impact against pool depth
  (roughly 20–30bps all-in per side at these sizes), and in local tests
  faster rotation (6–12h) consistently lost more to churn and whipsaw than
  it gained.
- **Tranched buys.** Each buy is split into two halves on consecutive bars,
  halving per-fill price impact and keeping the fill count well above the
  eight-trade guardrail. Sell proceeds never fund same-reply buys: after a
  rebalance that sells, the buys go out on the following bars.
- **Insurance.** A 7% per-position stop versus cost, an 8% equity drawdown
  guard that exits everything for 12 bars, and a small late-window round
  trip if the trade count is somehow still under eight. `max_slippage_bps`
  is 500 on every order.

No clock, environment or randomness is read; two runs on the same bars
produce byte-identical replies.

## Local backtest (honest numbers)

Simulator over the kit's public dev dataset (136 hourly bars per symbol,
a falling window: buy-and-hold −8.7% over the full span). Orders decided on
bar *k* fill at bar *k+1*'s open with the 10bps fee, 5bps slippage and
impact `1 + a/D` per hop against the recorded pool depths; positions are
flattened at the final close. The same simulator also ran the actual
`main.py` as a subprocess and matched to the cent. A "mirror" dataset
(every log return inverted) stands in for a rising window.

| Windows | Strategy mean / median | Buy-and-hold mean / median | Beat B&H | Max DD |
|---|---|---|---|---|
| Dev 72h, starts every 8h (9) | −0.62% / −0.56% | −2.92% / −3.21% | 6/9 | 2.0% |
| Dev 72h, starts every 4h (17) | −0.49% / −0.43% | −2.72% / −3.97% | 12/17 | 2.9% |
| Dev full 136h | +0.36% | −8.69% | yes | 2.2% |
| Mirror 72h, starts every 8h (9) | +0.14% / +0.42% | +2.28% / +2.48% | 4/9 | 5.3% |
| Mirror 72h, starts every 4h (17) | +0.45% / +0.42% | +2.04% / +3.28% | 7/17 | 5.3% |

Read plainly: this is a defensive book. In falling windows it loses much
less than buy-and-hold and usually beats it; in rising windows it lags by
roughly 1.5–2 points because of the late first entry and the cash gate, and
beats buy-and-hold only about 40% of the time. Parameters were chosen for
robustness across both datasets (slower and more concentrated variants were
tried; most were worse), not fitted to any single window. Trade counts ran
8–21 per 72h window, drawdowns stayed far under the 25% guardrail.

## Run

The grader runs `python3 -P -s main.py` and speaks
`agent-fun/bars-replay/v1` over stdin/stdout (one JSON line each way).
`vendor/makefun_bars.py` is the kit's Python shim, copied byte-identical;
`main.py` puts `vendor/` on `sys.path` itself. Standard library only.
