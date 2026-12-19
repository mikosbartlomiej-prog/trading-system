# Heartbeat Freshness Status

- Generated at: `2026-12-19T10:16:16.373328+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=7, STALE=0, MISSING=4, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 295 | 2026-12-19T10:11:21.756374+00:00 |
| `defense-monitor` | FRESH | 307 | 2026-12-19T10:11:09.438057+00:00 |
| `twitter-monitor` | FRESH | 287 | 2026-12-19T10:11:29.216971+00:00 |
| `reddit-monitor` | MISSING | n/a | — |
| `geo-monitor` | FRESH | 1808 | 2026-12-19T09:46:08.229612+00:00 |
| `politician-monitor` | FRESH | 9765 | 2026-12-19T07:33:31.394054+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 311 | 2026-12-19T10:11:05.681563+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 307 | 2026-12-19T10:11:09.721545+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

