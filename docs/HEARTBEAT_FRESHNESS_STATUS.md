# Heartbeat Freshness Status

- Generated at: `2026-12-09T18:16:36.392369+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=9, STALE=1, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 308 | 2026-12-09T18:11:28.125529+00:00 |
| `defense-monitor` | FRESH | 611 | 2026-12-09T18:06:25.334742+00:00 |
| `twitter-monitor` | FRESH | 285 | 2026-12-09T18:11:50.939705+00:00 |
| `reddit-monitor` | STALE | 42667 | 2026-12-09T06:25:29.574224+00:00 |
| `geo-monitor` | FRESH | 3612 | 2026-12-09T17:16:24.230995+00:00 |
| `politician-monitor` | FRESH | 2005 | 2026-12-09T17:43:11.848381+00:00 |
| `options-monitor` | FRESH | 322 | 2026-12-09T18:11:14.480245+00:00 |
| `options-exit-monitor` | FRESH | 310 | 2026-12-09T18:11:26.170950+00:00 |
| `price-monitor` | FRESH | 299 | 2026-12-09T18:11:37.046570+00:00 |
| `exit-monitor` | FRESH | 615 | 2026-12-09T18:06:21.490071+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

