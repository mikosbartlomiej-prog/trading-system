# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-12T19:58:33.910601+00:00`
**As of:** `2026-12-12T19:58:33.832871+00:00`
**Git HEAD:** `73d125f78b476f2ab0dd63ca0ab7aeeaa42c1267`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `2272` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `20` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 2272 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 2248 |
| `crypto-oversold-bounce` | 24 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `DOT/USD` | 238 |
| `BTC/USD` | 226 |
| `ETH/USD` | 226 |
| `SOL/USD` | 226 |
| `AVAX/USD` | 226 |
| `LINK/USD` | 226 |
| `LTC/USD` | 226 |
| `BCH/USD` | 226 |
| `UNI/USD` | 226 |
| `AAVE/USD` | 226 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 12 |
| `0.5-0.65` | 0 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 2260 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 2272 |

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
