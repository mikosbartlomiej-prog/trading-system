# Heartbeat Freshness Status

- Generated at: `2026-11-29T13:41:35.716030+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `2`

- Summary: FRESH=7, STALE=3, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 300 | 2026-11-29T13:36:35.565682+00:00 |
| `defense-monitor` | FRESH | 301 | 2026-11-29T13:36:34.376039+00:00 |
| `twitter-monitor` | FRESH | 272 | 2026-11-29T13:37:03.322128+00:00 |
| `reddit-monitor` | STALE | 122309 | 2026-11-28T03:43:06.638198+00:00 |
| `geo-monitor` | FRESH | 603 | 2026-11-29T13:31:32.771215+00:00 |
| `politician-monitor` | FRESH | 4129 | 2026-11-29T12:32:46.445169+00:00 |
| `options-monitor` | STALE | 143598 | 2026-11-27T21:48:17.485857+00:00 |
| `options-exit-monitor` | FRESH | 301 | 2026-11-29T13:36:34.934871+00:00 |
| `price-monitor` | STALE | 143530 | 2026-11-27T21:49:25.804706+00:00 |
| `exit-monitor` | FRESH | 290 | 2026-11-29T13:36:45.984497+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

