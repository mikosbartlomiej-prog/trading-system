# Gate Distribution Status (v3.24.0)

**Generated:** `2026-11-29T13:41:36.324795+00:00`
**As of:** `2026-11-29T13:41:36.100607+00:00`
**Git HEAD:** `9b025293a2fe957a4df0da17f2e5f173b546dc78`
**Window:** last 7 days
**Total ledger rows:** `18539`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.5% | 96/18539 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18539 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18539 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18066 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 283 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 190 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18539 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18066 |
| `crypto-breakdown` | 283 |
| `crypto-oversold-bounce` | 190 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18539 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18420 |
| `BLOCK` | 96 |
| `ALERT_ONLY` | 23 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18539 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18539 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18420 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
