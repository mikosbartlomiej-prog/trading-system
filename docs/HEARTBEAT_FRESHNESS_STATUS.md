# Heartbeat Freshness Status

- Generated at: `2026-12-21T12:12:51.188199+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=8, STALE=0, MISSING=3, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 404 | 2026-12-21T12:06:06.884073+00:00 |
| `defense-monitor` | FRESH | 373 | 2026-12-21T12:06:37.697726+00:00 |
| `twitter-monitor` | FRESH | 387 | 2026-12-21T12:06:23.731347+00:00 |
| `reddit-monitor` | FRESH | 40678 | 2026-12-21T00:54:52.717245+00:00 |
| `geo-monitor` | FRESH | 2496 | 2026-12-21T11:31:15.274487+00:00 |
| `politician-monitor` | FRESH | 4184 | 2026-12-21T11:03:07.417654+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 401 | 2026-12-21T12:06:09.723196+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 383 | 2026-12-21T12:06:28.641701+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

