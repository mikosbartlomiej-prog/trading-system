# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-11-30T15:59:35.040591+00:00`
**As of:** `2026-11-30T15:59:34.957469+00:00`
**Git HEAD:** `19bef0dd6217eadae132a18c7bcc3ba7f192e960`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1901` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1901 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 1879 |
| `crypto-oversold-bounce` | 22 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `ETH/USD` | 200 |
| `BTC/USD` | 189 |
| `SOL/USD` | 189 |
| `AVAX/USD` | 189 |
| `LINK/USD` | 189 |
| `DOT/USD` | 189 |
| `LTC/USD` | 189 |
| `BCH/USD` | 189 |
| `UNI/USD` | 189 |
| `AAVE/USD` | 189 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 11 |
| `0.5-0.65` | 0 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1890 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1901 |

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
| Last workflow run id | `46075523658` |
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
