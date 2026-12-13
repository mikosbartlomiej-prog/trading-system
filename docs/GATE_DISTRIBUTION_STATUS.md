# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-13T19:24:10.084287+00:00`
**As of:** `2026-12-13T19:24:09.824773+00:00`
**Git HEAD:** `329276ed0573c953a0e452df4be74e013e57f213`
**Window:** last 7 days
**Total ledger rows:** `18966`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.4% | 74/18966 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18966 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18966 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18439 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 336 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 191 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18966 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18439 |
| `crypto-oversold-bounce` | 336 |
| `crypto-breakdown` | 191 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18966 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18798 |
| `ALERT_ONLY` | 94 |
| `BLOCK` | 74 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18966 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18966 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18798 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
