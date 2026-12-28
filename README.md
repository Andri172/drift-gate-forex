# drift-gate-forex

[![make.fun · predicted-forex-week-01](https://make.fun/badge/predicted-forex-week-01.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![rank](https://make.fun/badge/predicted-forex-week-01/Andri172/drift-gate-forex/rank.svg)](https://make.fun/bounty/predicted-forex-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![reward](https://make.fun/badge/predicted-forex-week-01/Andri172/drift-gate-forex/reward.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)

Live forex paper-trading bot for the predicted.gg week race (make.fun predicted-forex-week-01).
EMA trend filter on EUR/USD, GBP/USD, AUD/USD and USD/CAD (MASSIVE_FX), max 32% of
equity deployed, long-only, flattens before the deadline. Every order is tagged
`mf1.<commit8>.<n>`; a scheduled small round-trip guarantees at least 10 window fills.
Entrypoint `main.py` copies `PREDICTED.json` to `/output/PREDICTED.json`.
Bot: `node/bot.mjs` (Node 22, no dependencies). API key via env, never committed.

## Run it

```sh
PREDICTED_API_KEY=... COMMIT8=<commit8> node node/bot.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=tv86zvxh&utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)</sub>
