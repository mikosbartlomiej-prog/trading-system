# Heartbeat Freshness Status

- Generated at: `2026-12-07T15:59:26.294647+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=9, STALE=1, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 174 | 2026-12-07T15:56:31.832832+00:00 |
| `defense-monitor` | FRESH | 191 | 2026-12-07T15:56:15.658530+00:00 |
| `twitter-monitor` | FRESH | 172 | 2026-12-07T15:56:33.879645+00:00 |
| `reddit-monitor` | STALE | 46777 | 2026-12-07T02:59:48.968195+00:00 |
| `geo-monitor` | FRESH | 1690 | 2026-12-07T15:31:16.574182+00:00 |
| `politician-monitor` | FRESH | 4166 | 2026-12-07T14:50:00.678663+00:00 |
| `options-monitor` | FRESH | 181 | 2026-12-07T15:56:24.808789+00:00 |
| `options-exit-monitor` | FRESH | 197 | 2026-12-07T15:56:08.891578+00:00 |
| `price-monitor` | FRESH | 165 | 2026-12-07T15:56:41.338070+00:00 |
| `exit-monitor` | FRESH | 194 | 2026-12-07T15:56:12.493206+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

