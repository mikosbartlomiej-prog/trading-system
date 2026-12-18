# Heartbeat Freshness Status

- Generated at: `2026-12-18T10:44:57.772063+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 229 | 2026-12-18T10:41:08.374376+00:00 |
| `defense-monitor` | FRESH | 206 | 2026-12-18T10:41:32.207990+00:00 |
| `twitter-monitor` | FRESH | 212 | 2026-12-18T10:41:25.482814+00:00 |
| `reddit-monitor` | FRESH | 43340 | 2026-12-17T22:42:38.202072+00:00 |
| `geo-monitor` | FRESH | 17234 | 2026-12-18T05:57:43.915465+00:00 |
| `politician-monitor` | FRESH | 11518 | 2026-12-18T07:32:59.388150+00:00 |
| `options-monitor` | FRESH | 45460 | 2026-12-17T22:07:18.024688+00:00 |
| `options-exit-monitor` | FRESH | 235 | 2026-12-18T10:41:03.097608+00:00 |
| `price-monitor` | FRESH | 45285 | 2026-12-17T22:10:13.261133+00:00 |
| `exit-monitor` | FRESH | 197 | 2026-12-18T10:41:41.036599+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

