# Heartbeat Freshness Status

- Generated at: `2026-11-30T15:59:34.837766+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=8, STALE=1, MISSING=2, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 178 | 2026-11-30T15:56:36.720115+00:00 |
| `defense-monitor` | FRESH | 775 | 2026-11-30T15:46:40.176176+00:00 |
| `twitter-monitor` | FRESH | 149 | 2026-11-30T15:57:05.892148+00:00 |
| `reddit-monitor` | MISSING | n/a | — |
| `geo-monitor` | FRESH | 769 | 2026-11-30T15:46:45.400780+00:00 |
| `politician-monitor` | STALE | 9707 | 2026-11-30T13:17:47.516834+00:00 |
| `options-monitor` | FRESH | 162 | 2026-11-30T15:56:52.614739+00:00 |
| `options-exit-monitor` | FRESH | 170 | 2026-11-30T15:56:45.047691+00:00 |
| `price-monitor` | FRESH | 454 | 2026-11-30T15:52:00.642798+00:00 |
| `exit-monitor` | FRESH | 170 | 2026-11-30T15:56:45.067362+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

