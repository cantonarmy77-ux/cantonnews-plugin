---
name: canton-markets
description: Look up Canton Coin (CC) price and where to buy it, tokens on Canton, and network statistics or history. Use for any question about prices, volume, validators, transactions or supply on Canton.
---

# Canton markets and network data

Every figure has an observation: its value, unit, window, source, `observed_at` and `state`.

- `fresh`: state it as current, with its time.
- `stale`: use it only as a past figure with its date.
- `unknown`: the source gives no time. Say so, and do not call it current.

**Prices.** `get_cc_market` covers CC and where to buy it. For other tokens use `get_canton_tokens`. If `ambiguous` is true, several issuers share that symbol: list them with their issuer and asset id and ask which one is meant. Entries under `suggestions` are different tokens.

**Yields.** CantonNews does not publish yields, APYs or pool rates. Say so and point to the project's own site for its current rate. Use `search_cantonnews` for reporting about the project. Do not take a rate from an old article and present it as current.

**History.** `get_network_history` marks each series as `cumulative` or `daily`. The change in a cumulative total is the last point minus the first. A seven-day comparison can contain eight dated points. Do not add up points of a cumulative series.

These figures are information, not advice. Do not recommend buying or selling.
