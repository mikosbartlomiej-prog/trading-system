# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-26T11:13:26.512441+00:00`
**As of:** `2026-12-26T11:13:26.463489+00:00`
**Git HEAD:** `95fc7caa21589f6fc989ab7085036acf7d553ce5`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1357` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1357 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 1303 |
| `crypto-oversold-bounce` | 54 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `SOL/USD` | 145 |
| `UNI/USD` | 145 |
| `ETH/USD` | 136 |
| `BTC/USD` | 133 |
| `AVAX/USD` | 133 |
| `LINK/USD` | 133 |
| `DOT/USD` | 133 |
| `LTC/USD` | 133 |
| `BCH/USD` | 133 |
| `AAVE/USD` | 133 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 3 |
| `0.5-0.65` | 24 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1330 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1357 |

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
| Last workflow run id | `51864532448` |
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
