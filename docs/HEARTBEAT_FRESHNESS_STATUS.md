# Heartbeat Freshness Status

- Generated at: `2026-12-28T13:36:01.791249+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=9, STALE=0, MISSING=2, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 560 | 2026-12-28T13:26:41.499003+00:00 |
| `defense-monitor` | FRESH | 246 | 2026-12-28T13:31:55.633401+00:00 |
| `twitter-monitor` | FRESH | 241 | 2026-12-28T13:32:01.227781+00:00 |
| `reddit-monitor` | MISSING | n/a | — |
| `geo-monitor` | FRESH | 258 | 2026-12-28T13:31:43.781317+00:00 |
| `politician-monitor` | FRESH | 7341 | 2026-12-28T11:33:40.463339+00:00 |
| `options-monitor` | FRESH | 261 | 2026-12-28T13:31:41.240525+00:00 |
| `options-exit-monitor` | FRESH | 560 | 2026-12-28T13:26:41.861769+00:00 |
| `price-monitor` | FRESH | 253 | 2026-12-28T13:31:48.874754+00:00 |
| `exit-monitor` | FRESH | 559 | 2026-12-28T13:26:42.443112+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

