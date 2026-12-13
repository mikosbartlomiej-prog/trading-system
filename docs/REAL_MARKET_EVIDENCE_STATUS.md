# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-13T19:24:09.556359+00:00`
**As of:** `2026-12-13T19:24:09.459410+00:00`
**Git HEAD:** `329276ed0573c953a0e452df4be74e013e57f213`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `2368` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 2368 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 25 |
| `crypto-momentum` | 2247 |
| `crypto-oversold-bounce` | 96 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `BTC/USD` | 256 |
| `SOL/USD` | 256 |
| `ETH/USD` | 232 |
| `AVAX/USD` | 232 |
| `LINK/USD` | 232 |
| `DOT/USD` | 232 |
| `LTC/USD` | 232 |
| `BCH/USD` | 232 |
| `UNI/USD` | 232 |
| `AAVE/USD` | 232 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 0 |
| `0.5-0.65` | 48 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 2320 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 2368 |

## Data-failure signature (latest workflow_health diagnostic_token_counts)

| Token | Count |
|---|---|
| (none) | 0 |

## Progress toward N=50 unlock

| Metric | Value |
|---|---|
| `real_market_opportunities_count` (lifetime) | `0` |
| Target | `50` |
| Rolling window (days) | `3` |
| Rolling avg opportunities/day | `0.000` |
| Estimated days to N=50 | `UNKNOWN` |

## Workflow context

| Field | Value |
|---|---|
| Last workflow run id | `48942975682` |
| Last workflow run conclusion | `success` |
| Last collector status | `SHADOW_COLLECTION_SKIPPED_NO_MARKET_DATA` |
| Secrets status | `SECRETS_AVAILABLE` |

## Safety invariants

- `edge_gate_enabled`: `false`
- `allow_broker_paper`: `false`
- `live_trading_supported`: `false`
- `observations_count_as_opportunities`: `false`

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
