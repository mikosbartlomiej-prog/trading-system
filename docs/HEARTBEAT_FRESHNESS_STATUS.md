# Heartbeat Freshness Status

- Generated at: `2026-12-04T05:28:56.054148+00:00`
- US market session: **CLOSED** (closed)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 189 | 2026-12-04T05:25:47.497614+00:00 |
| `defense-monitor` | FRESH | 199 | 2026-12-04T05:25:36.892973+00:00 |
| `twitter-monitor` | FRESH | 171 | 2026-12-04T05:26:05.051706+00:00 |
| `reddit-monitor` | FRESH | 29308 | 2026-12-03T21:20:28.429237+00:00 |
| `geo-monitor` | FRESH | 785 | 2026-12-04T05:15:50.646678+00:00 |
| `politician-monitor` | FRESH | 6997 | 2026-12-04T03:32:19.063506+00:00 |
| `options-monitor` | FRESH | 34352 | 2026-12-03T19:56:24.002104+00:00 |
| `options-exit-monitor` | FRESH | 193 | 2026-12-04T05:25:43.287028+00:00 |
| `price-monitor` | FRESH | 34336 | 2026-12-03T19:56:40.457663+00:00 |
| `exit-monitor` | FRESH | 202 | 2026-12-04T05:25:34.064473+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

