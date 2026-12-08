# Heartbeat Freshness Status

- Generated at: `2026-12-08T15:48:58.248425+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=9, STALE=1, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 452 | 2026-12-08T15:41:26.717144+00:00 |
| `defense-monitor` | FRESH | 156 | 2026-12-08T15:46:21.921417+00:00 |
| `twitter-monitor` | FRESH | 141 | 2026-12-08T15:46:37.585861+00:00 |
| `reddit-monitor` | STALE | 30244 | 2026-12-08T07:24:53.955984+00:00 |
| `geo-monitor` | FRESH | 1962 | 2026-12-08T15:16:16.051734+00:00 |
| `politician-monitor` | FRESH | 4560 | 2026-12-08T14:32:57.876900+00:00 |
| `options-monitor` | FRESH | 1052 | 2026-12-08T15:31:25.828695+00:00 |
| `options-exit-monitor` | FRESH | 162 | 2026-12-08T15:46:15.962810+00:00 |
| `price-monitor` | FRESH | 152 | 2026-12-08T15:46:26.475027+00:00 |
| `exit-monitor` | FRESH | 161 | 2026-12-08T15:46:17.101140+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

