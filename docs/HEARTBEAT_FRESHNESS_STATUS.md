# Heartbeat Freshness Status

- Generated at: `2026-12-16T00:38:32.390063+00:00`
- US market session: **CLOSED** (after_hours)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 162 | 2026-12-16T00:35:50.581050+00:00 |
| `defense-monitor` | FRESH | 146 | 2026-12-16T00:36:06.407893+00:00 |
| `twitter-monitor` | FRESH | 141 | 2026-12-16T00:36:11.390424+00:00 |
| `reddit-monitor` | FRESH | 31382 | 2026-12-15T15:55:29.948410+00:00 |
| `geo-monitor` | FRESH | 2262 | 2026-12-16T00:00:50.224924+00:00 |
| `politician-monitor` | FRESH | 2154 | 2026-12-16T00:02:38.224889+00:00 |
| `options-monitor` | FRESH | 16960 | 2026-12-15T19:55:52.498640+00:00 |
| `options-exit-monitor` | FRESH | 156 | 2026-12-16T00:35:56.353624+00:00 |
| `price-monitor` | FRESH | 16950 | 2026-12-15T19:56:02.423452+00:00 |
| `exit-monitor` | FRESH | 167 | 2026-12-16T00:35:45.243974+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

