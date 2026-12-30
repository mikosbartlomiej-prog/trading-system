# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-30T12:09:46.130921+00:00`
**As of:** `2026-12-30T12:09:46.058490+00:00`
**Git HEAD:** `6ddd260ac6181779cf51fd592afe764e84cadebe`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1450` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1450 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 1450 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `BTC/USD` | 145 |
| `ETH/USD` | 145 |
| `SOL/USD` | 145 |
| `AVAX/USD` | 145 |
| `LINK/USD` | 145 |
| `DOT/USD` | 145 |
| `LTC/USD` | 145 |
| `BCH/USD` | 145 |
| `UNI/USD` | 145 |
| `AAVE/USD` | 145 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 0 |
| `0.5-0.65` | 0 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1450 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1450 |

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
| Last workflow run id | `52611911128` |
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
