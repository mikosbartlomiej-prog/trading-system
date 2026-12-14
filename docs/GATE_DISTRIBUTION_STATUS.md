# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-14T21:25:12.971759+00:00`
**As of:** `2026-12-14T21:25:12.793522+00:00`
**Git HEAD:** `16d5d7d5295b6b11de90089faa073ac92a5c42db`
**Window:** last 7 days
**Total ledger rows:** `19252`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.4% | 70/19252 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 19252 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 19252 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18835 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 284 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 133 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 19252 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18835 |
| `crypto-oversold-bounce` | 284 |
| `crypto-breakdown` | 133 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 19252 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 19098 |
| `ALERT_ONLY` | 84 |
| `BLOCK` | 70 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 19252 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 19252 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 19098 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
