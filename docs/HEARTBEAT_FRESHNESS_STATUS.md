# Heartbeat Freshness Status

- Generated at: `2026-12-10T20:01:21.784599+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=8, STALE=2, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 322 | 2026-12-10T19:55:59.590070+00:00 |
| `defense-monitor` | FRESH | 313 | 2026-12-10T19:56:09.217433+00:00 |
| `twitter-monitor` | FRESH | 309 | 2026-12-10T19:56:12.471747+00:00 |
| `reddit-monitor` | STALE | 35526 | 2026-12-10T10:09:15.341264+00:00 |
| `geo-monitor` | FRESH | 921 | 2026-12-10T19:46:00.861951+00:00 |
| `politician-monitor` | STALE | 10703 | 2026-12-10T17:02:58.353502+00:00 |
| `options-monitor` | FRESH | 326 | 2026-12-10T19:55:55.595985+00:00 |
| `options-exit-monitor` | FRESH | 317 | 2026-12-10T19:56:04.949236+00:00 |
| `price-monitor` | FRESH | 305 | 2026-12-10T19:56:16.668199+00:00 |
| `exit-monitor` | FRESH | 326 | 2026-12-10T19:55:55.947758+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

