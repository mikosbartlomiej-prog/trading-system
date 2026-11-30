# Gate Distribution Status (v3.24.0)

**Generated:** `2026-11-30T15:59:35.505281+00:00`
**As of:** `2026-11-30T15:59:35.263498+00:00`
**Git HEAD:** `19bef0dd6217eadae132a18c7bcc3ba7f192e960`
**Window:** last 7 days
**Total ledger rows:** `18801`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 60/18801 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18801 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18801 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18542 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 165 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 94 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18801 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18542 |
| `crypto-breakdown` | 165 |
| `crypto-oversold-bounce` | 94 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18801 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18730 |
| `BLOCK` | 60 |
| `ALERT_ONLY` | 11 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18801 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18801 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18730 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
