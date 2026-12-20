# Strategy — Volatility-scaled dip buyer with trend gate + momentum kicker

Hourly Solana Trading Bot Sprint (`u-vinzsenzo-hourly-solana-trading-5475075b`).
$10,000 paper, seven Solana assets, hourly bars, 3-day final window.
Highest net PnL wins; a prize needs net PnL above buy-and-hold.

## Idea

Crypto hourly bars mean-revert on short washouts more reliably than they
trend, but a dip in a collapsing asset is a falling knife. So the bot buys
dips only when the longer trend is not broken, adds a small momentum
sleeve for genuine breakouts, and keeps a probe sleeve so a quiet window
still clears the 8-trade minimum.

## Sleeves

| Sleeve | Entry | Size | Exit (TP / stop / max hold) |
|---|---|---|---|
| Dip | 6h return ≤ −3% AND 48h return > −20% | 20% of equity, halved if 24h range > 30% | +4% / −7% / 24 bars |
| Momentum | 24h return ≥ +12% AND 6h return ≥ +2% | 10% of equity | +5% / −6% / 24 bars |
| Probe | no buy in 10 bars; deepest 12h dipper ≤ −2% | 5% of equity | +2.5% / −8% / 12 bars |

## Risk rules

- Long only, no leverage, one open position per symbol.
- Every buy leaves ≥ 10% of equity in cash; buys capped by the harness
  25%-of-equity max-weight rule and the $1 minimum notional.
- Exits are decided on the cost-basis return of the held position, so
  fees are already counted; exits run before entries each bar.
- Deterministic: fixed symbol order, no clock, no randomness, no
  environment reads — the two grading runs agree byte for byte.

## Tuning (offline replay vs `grade-local --driver process`)

- First grade: −$84.83, 13 trades — exits almost never fired. Debug showed
  a fill's `decided_bar` is a millisecond timestamp, not a batch seq, so
  the max-hold age was hugely negative and never triggered; positions
  were held to the flatten. Fixed by recording the decided seq at order
  time. After the fix the grade matches the offline replay.
- Dip 6h/−3% with a 24-bar cap beat 12h/−5% and 48-bar holds on every
  warmup split (offline: +$159 / +$174 / +$153 at warmups 48 / 0 / 64,
  vs −$49 / −$33 / −$14 for the first draft). Momentum at +12% never
  fires on the dev window; it is kept as a breakout-only sleeve for the
  unseen final window. The probe sleeve is what keeps the trade count
  above the 8-trade minimum in quiet stretches (dip-only: 6 trades).

## Files

- `main.py` — the bot (Python 3.13, stdlib only).
- `vendor/makefun_bars.py` — the kit's own protocol shim, copied per its header.
