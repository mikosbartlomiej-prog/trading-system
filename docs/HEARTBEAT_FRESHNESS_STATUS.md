# Heartbeat Freshness Status

- Generated at: `2026-12-13T19:24:09.216022+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `2`

- Summary: FRESH=7, STALE=3, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 196 | 2026-12-13T19:20:53.278087+00:00 |
| `defense-monitor` | FRESH | 191 | 2026-12-13T19:20:57.892590+00:00 |
| `twitter-monitor` | FRESH | 169 | 2026-12-13T19:21:20.703628+00:00 |
| `reddit-monitor` | STALE | 114082 | 2026-12-12T11:42:47.562078+00:00 |
| `geo-monitor` | FRESH | 1394 | 2026-12-13T19:00:54.783597+00:00 |
| `politician-monitor` | FRESH | 2207 | 2026-12-13T18:47:22.676467+00:00 |
| `options-monitor` | STALE | 133400 | 2026-12-12T06:20:49.635232+00:00 |
| `options-exit-monitor` | FRESH | 494 | 2026-12-13T19:15:54.755826+00:00 |
| `price-monitor` | STALE | 133296 | 2026-12-12T06:22:33.102313+00:00 |
| `exit-monitor` | FRESH | 193 | 2026-12-13T19:20:56.284808+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

