# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-16T15:34:35.792618+00:00`
**As of:** `2026-12-16T15:34:35.603972+00:00`
**Git HEAD:** `8346c680bf5347dd0f0a5ff52f2b489f066507e3`
**Window:** last 7 days
**Total ledger rows:** `18554`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 58/18554 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18554 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18554 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18233 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 188 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 133 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18554 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18233 |
| `crypto-oversold-bounce` | 188 |
| `crypto-breakdown` | 133 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18554 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18448 |
| `BLOCK` | 58 |
| `ALERT_ONLY` | 48 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18554 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18554 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18448 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
