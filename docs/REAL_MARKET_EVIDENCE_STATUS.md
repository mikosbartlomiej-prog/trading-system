# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-08T15:48:58.454763+00:00`
**As of:** `2026-12-08T15:48:58.371331+00:00`
**Git HEAD:** `5df2a1b000a1a961940c6509397fb247714742a2`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1918` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `20` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1918 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 1822 |
| `crypto-oversold-bounce` | 96 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `ETH/USD` | 223 |
| `AVAX/USD` | 199 |
| `BTC/USD` | 187 |
| `SOL/USD` | 187 |
| `LINK/USD` | 187 |
| `DOT/USD` | 187 |
| `LTC/USD` | 187 |
| `BCH/USD` | 187 |
| `UNI/USD` | 187 |
| `AAVE/USD` | 187 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 12 |
| `0.5-0.65` | 36 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1870 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1918 |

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
| Last workflow run id | `47976242717` |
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
