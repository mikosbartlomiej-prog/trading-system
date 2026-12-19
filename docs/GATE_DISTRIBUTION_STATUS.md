# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-19T10:16:17.109062+00:00`
**As of:** `2026-12-19T10:16:16.852439+00:00`
**Git HEAD:** `d5ae1870eea45253d881dfd87a042a1e40eb5f94`
**Window:** last 7 days
**Total ledger rows:** `18261`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.2% | 35/18261 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18261 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18261 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17782 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 241 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 238 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18261 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17782 |
| `crypto-breakdown` | 241 |
| `crypto-oversold-bounce` | 238 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18261 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18130 |
| `ALERT_ONLY` | 96 |
| `BLOCK` | 35 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18261 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18261 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18130 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
