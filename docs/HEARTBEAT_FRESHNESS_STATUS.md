# Heartbeat Freshness Status

- Generated at: `2026-12-29T12:57:36.801548+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=7, STALE=0, MISSING=4, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 410 | 2026-12-29T12:50:46.883773+00:00 |
| `defense-monitor` | FRESH | 403 | 2026-12-29T12:50:53.967228+00:00 |
| `twitter-monitor` | FRESH | 387 | 2026-12-29T12:51:09.869116+00:00 |
| `reddit-monitor` | MISSING | n/a | — |
| `geo-monitor` | FRESH | 703 | 2026-12-29T12:45:53.536230+00:00 |
| `politician-monitor` | FRESH | 1546 | 2026-12-29T12:31:50.310597+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 707 | 2026-12-29T12:45:49.969419+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 408 | 2026-12-29T12:50:49.299507+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

