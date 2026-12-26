# Heartbeat Freshness Status

- Generated at: `2026-12-26T11:13:26.332681+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 104 | 2026-12-26T11:11:42.619810+00:00 |
| `defense-monitor` | FRESH | 405 | 2026-12-26T11:06:41.234936+00:00 |
| `twitter-monitor` | FRESH | 373 | 2026-12-26T11:07:13.444096+00:00 |
| `reddit-monitor` | FRESH | 41079 | 2026-12-25T23:48:47.460178+00:00 |
| `geo-monitor` | FRESH | 702 | 2026-12-26T11:01:44.546086+00:00 |
| `politician-monitor` | FRESH | 10547 | 2026-12-26T08:17:39.514843+00:00 |
| `options-monitor` | FRESH | 55037 | 2026-12-25T19:56:09.588687+00:00 |
| `options-exit-monitor` | FRESH | 99 | 2026-12-26T11:11:47.712549+00:00 |
| `price-monitor` | FRESH | 42382 | 2026-12-25T23:27:04.681992+00:00 |
| `exit-monitor` | FRESH | 111 | 2026-12-26T11:11:35.157238+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

