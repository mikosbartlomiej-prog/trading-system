# Heartbeat Freshness Status

- Generated at: `2026-12-03T04:08:50.010317+00:00`
- US market session: **CLOSED** (closed)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 140 | 2026-12-03T04:06:30.339370+00:00 |
| `defense-monitor` | FRESH | 442 | 2026-12-03T04:01:27.690033+00:00 |
| `twitter-monitor` | FRESH | 416 | 2026-12-03T04:01:53.870282+00:00 |
| `reddit-monitor` | FRESH | 39212 | 2026-12-02T17:15:17.722386+00:00 |
| `geo-monitor` | FRESH | 1333 | 2026-12-03T03:46:36.761500+00:00 |
| `politician-monitor` | FRESH | 1229 | 2026-12-03T03:48:21.260793+00:00 |
| `options-monitor` | FRESH | 29837 | 2026-12-02T19:51:32.717603+00:00 |
| `options-exit-monitor` | FRESH | 150 | 2026-12-03T04:06:20.482352+00:00 |
| `price-monitor` | FRESH | 29530 | 2026-12-02T19:56:39.716325+00:00 |
| `exit-monitor` | FRESH | 143 | 2026-12-03T04:06:27.125662+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

