# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-05T13:39:16.080513+00:00`
**As of:** `2026-12-05T13:39:15.850179+00:00`
**Git HEAD:** `e1a0ff02da991fb152c9a468b3bcbb3dde266860`
**Window:** last 7 days
**Total ledger rows:** `18779`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.6% | 109/18779 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18779 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18779 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18391 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 330 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 58 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18779 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18391 |
| `crypto-oversold-bounce` | 330 |
| `crypto-breakdown` | 58 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18779 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18590 |
| `BLOCK` | 109 |
| `ALERT_ONLY` | 80 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18779 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18779 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18590 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
