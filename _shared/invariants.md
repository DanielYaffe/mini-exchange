# Invariants - what the checker enforces after every load test

These hold at every stage. A run whose checker output contains a violation fails, whatever its throughput.

| # | Invariant | How it is checked |
|---|---|---|
| I1 | Fills add up: for every order, sum of fill quantities == filled quantity, and filled <= original quantity | sum fills per order, compare to order row/event |
| I2 | No order fills twice: each fill id appears once, and a fully filled order gets no further fills | count fill ids; scan fills after `filled == qty` |
| I3 | Trades balance: every trade has exactly one buy fill and one sell fill with equal quantity and price | group fills by trade id |
| I4 | No balance goes negative (cash or position) for any account | final balances, plus running balance replay over the fill log |
| I5 | Conservation: total cash and total shares across all accounts are unchanged by trading | sum before vs after |
| I6 | Price-time priority: a resting order is never skipped by a worse-priced or later order at the same price | replay fills against book order (added when matching moves in-memory, Stage 3) |

Rules:
- The checker reads the source of truth for the stage (Postgres in Stages 1-2, the event log from Stage 4) and prints one line per violation plus a final `pass` / `fail: <n> violations`.
- A new invariant is added here first, then to the checker, then it applies to all later stages.
