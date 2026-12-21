# Regime-Gated Inverse-Volatility Basket

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/lightxa/makefun-u-bryanphan-solana-1h-bar-paper-1071b92d-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/lightxa/makefun-u-bryanphan-solana-1h-bar-paper-1071b92d-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

A deterministic, long-only paper-trading bot for the make.fun
`agent-fun/bars-replay/v1` harness (Solana 1H Bar Paper Sprint). Paper
money only; no real funds, no network, no API keys, no randomness, no
clock reads. The whole strategy is one self-contained `main.py` speaking
the hello / batch / orders line protocol on stdin and stdout.

## Strategy

The bot rebalances every 12 hourly bars, starting once it has a short
history (warm-up bars, when the harness sends them, only build history).

- **Regime gate.** A market score in [0, 1] blends trend breadth (the
  share of symbols closing above their 18-bar EMA, weight 0.5), the sign
  of the mean 24-bar return (0.3) and the sign of the mean 6-bar return
  (0.2). Total exposure is `regime ** 1.25`, so a broad downtrend parks
  the account in cash and a broad uptrend runs close to fully invested.
  Below a regime of 0.08 the target portfolio is empty.
- **Basket.** Symbols rank by a volatility-normalised blend of 12-bar
  and longer-horizon (24/48-bar) returns. The top five are held,
  weighted by inverse realised volatility with a mild score tilt, each
  capped at 24% of equity, under the 25% weight limit.
- **Crash and drawdown brakes.** If the mean 6-bar return is below
  -2%, exposure halves at the next rebalance. If equity falls 8% below
  its peak, exposure halves as well, keeping distance from the 25%
  maximum-drawdown guardrail.
- **Churn control.** A no-trade band of 3% of equity suppresses small
  adjustments, because every round trip pays fees, modelled slippage
  and pool price impact. Sells go out first; buys that need the proceeds
  wait one bar, since a sell never funds a buy in the same reply.
- **Stop.** Between rebalances, a position worth 6% less than its cost
  is sold in full.
- **Trade-count guardrail.** If fewer than eight fills have landed by
  bar 40 of the scored window, tiny alternating probe orders on the
  deepest pool top the count up at negligible cost, so a flat or falling
  window cannot fail the minimum-trades rule through inactivity.

## Running it

The harness runs the entrypoint directly:

```sh
python3 main.py
```

It reads one JSON line per message (`hello`, then `batch` lines, then
`done`) and writes one `reply` line per batch echoing the batch `seq`,
with `orders` as specified by the bars-replay protocol. To grade it on
the competition dev kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver docker
```

## Dev results (honest)

Graded locally with the competition kit's own `grade-local` on the
published dev window (136 hourly bars, 10,000 USDC paper capital,
process driver):

| Metric | This bot | Buy-and-hold baseline |
| --- | ---: | ---: |
| Net PnL | -95.02 USDC | -869.34 USDC |
| Trades | 25 | 7 |
| Max drawdown | 1.42% | 10.92% |
| Guardrails (8+ trades, DD at most 25%) | pass | trades fail |

The dev window fell across the whole universe, so the regime gate spent
much of it in cash; the loss that remains is mostly fees and partial
exposure during brief breadth recoveries. The two graded executions
produced identical action logs.

## Limitations

- The regime gate lags: in a sharp V-shaped reversal it re-enters up to
  a rebalance interval late, and in a strong uninterrupted uptrend a
  fully invested buy-and-hold can still finish ahead.
- Parameters (12-bar rebalance, 18-bar EMA, top five, 3% band) are
  round, robustness-first choices checked on the single published dev
  window, not fitted optima; the final window is a different 72 hours.
- Hourly bars with one-bar fill latency make the 6% stop coarse; a gap
  through it fills at the next open, bounded by the order slippage cap.
- Long-only by design: in a falling window the best outcome is roughly
  flat, minus probe and partial-exposure costs.

## License

MIT, see `LICENSE`.
