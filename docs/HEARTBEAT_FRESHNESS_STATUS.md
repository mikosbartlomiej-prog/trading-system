# Heartbeat Freshness Status

- Generated at: `2026-12-14T21:25:12.223256+00:00`
- US market session: **CLOSED** (after_hours)
- Stale threshold in effect: `86400s`
- Exit code: `2`

- Summary: FRESH=9, STALE=1, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 158 | 2026-12-14T21:22:33.853510+00:00 |
| `defense-monitor` | FRESH | 254 | 2026-12-14T21:20:57.865253+00:00 |
| `twitter-monitor` | FRESH | 231 | 2026-12-14T21:21:20.933241+00:00 |
| `reddit-monitor` | STALE | 207745 | 2026-12-12T11:42:47.562078+00:00 |
| `geo-monitor` | FRESH | 555 | 2026-12-14T21:15:57.719642+00:00 |
| `politician-monitor` | FRESH | 8545 | 2026-12-14T19:02:46.839602+00:00 |
| `options-monitor` | FRESH | 5362 | 2026-12-14T19:55:49.776472+00:00 |
| `options-exit-monitor` | FRESH | 263 | 2026-12-14T21:20:49.098208+00:00 |
| `price-monitor` | FRESH | 5348 | 2026-12-14T19:56:03.888543+00:00 |
| `exit-monitor` | FRESH | 246 | 2026-12-14T21:21:06.182851+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

