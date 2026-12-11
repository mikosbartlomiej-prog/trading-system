# Heartbeat Freshness Status

- Generated at: `2026-12-11T21:15:10.619913+00:00`
- US market session: **CLOSED** (after_hours)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 239 | 2026-12-11T21:11:11.334767+00:00 |
| `defense-monitor` | FRESH | 552 | 2026-12-11T21:05:58.295834+00:00 |
| `twitter-monitor` | FRESH | 539 | 2026-12-11T21:06:12.041436+00:00 |
| `reddit-monitor` | FRESH | 35508 | 2026-12-11T11:23:23.065622+00:00 |
| `geo-monitor` | FRESH | 3554 | 2026-12-11T20:15:56.773929+00:00 |
| `politician-monitor` | FRESH | 746 | 2026-12-11T21:02:44.443607+00:00 |
| `options-monitor` | FRESH | 4753 | 2026-12-11T19:55:58.035880+00:00 |
| `options-exit-monitor` | FRESH | 249 | 2026-12-11T21:11:01.746221+00:00 |
| `price-monitor` | FRESH | 4747 | 2026-12-11T19:56:03.552200+00:00 |
| `exit-monitor` | FRESH | 257 | 2026-12-11T21:10:53.529270+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

