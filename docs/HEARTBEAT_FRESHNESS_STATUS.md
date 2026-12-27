# Heartbeat Freshness Status

- Generated at: `2026-12-27T11:23:09.866847+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `2`

- Summary: FRESH=8, STALE=2, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 392 | 2026-12-27T11:16:37.372033+00:00 |
| `defense-monitor` | FRESH | 391 | 2026-12-27T11:16:39.177704+00:00 |
| `twitter-monitor` | FRESH | 381 | 2026-12-27T11:16:48.553414+00:00 |
| `reddit-monitor` | FRESH | 36743 | 2026-12-27T01:10:47.056924+00:00 |
| `geo-monitor` | FRESH | 376 | 2026-12-27T11:16:53.595930+00:00 |
| `politician-monitor` | FRESH | 294 | 2026-12-27T11:18:16.160916+00:00 |
| `options-monitor` | STALE | 142020 | 2026-12-25T19:56:09.588687+00:00 |
| `options-exit-monitor` | FRESH | 681 | 2026-12-27T11:11:48.963308+00:00 |
| `price-monitor` | STALE | 129365 | 2026-12-25T23:27:04.681992+00:00 |
| `exit-monitor` | FRESH | 376 | 2026-12-27T11:16:54.024019+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

