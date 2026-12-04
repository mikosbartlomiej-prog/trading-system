# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-04T05:28:56.893225+00:00`
**As of:** `2026-12-04T05:28:56.638893+00:00`
**Git HEAD:** `b00fca5d01eccd8d15f362236f20178cc366587d`
**Window:** last 7 days
**Total ledger rows:** `17684`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.4% | 62/17684 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 17684 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 17684 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17414 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 140 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 130 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 17684 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17414 |
| `crypto-oversold-bounce` | 140 |
| `crypto-breakdown` | 130 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 17684 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 17590 |
| `BLOCK` | 62 |
| `ALERT_ONLY` | 32 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 17684 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 17684 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 17590 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
