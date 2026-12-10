# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-10T20:01:22.367965+00:00`
**As of:** `2026-12-10T20:01:22.187416+00:00`
**Git HEAD:** `efbb5c471b08aa4b08d994531e3f522e4eb927ca`
**Window:** last 7 days
**Total ledger rows:** `19538`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.9% | 169/19538 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 19538 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 19538 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18572 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 596 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 370 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 19538 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18572 |
| `crypto-oversold-bounce` | 596 |
| `crypto-breakdown` | 370 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 19538 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 19240 |
| `BLOCK` | 169 |
| `ALERT_ONLY` | 129 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 19538 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 19538 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 19240 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
