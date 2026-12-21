# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-21T12:12:52.083809+00:00`
**As of:** `2026-12-21T12:12:51.788840+00:00`
**Git HEAD:** `15e0cefc2c7b9f5d5cbaf694e3c7f017bb6b4aa9`
**Window:** last 7 days
**Total ledger rows:** `18483`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.1% | 22/18483 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18483 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18483 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18151 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 168 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 164 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18483 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18151 |
| `crypto-breakdown` | 168 |
| `crypto-oversold-bounce` | 164 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18483 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18390 |
| `ALERT_ONLY` | 71 |
| `BLOCK` | 22 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18483 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18483 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18390 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
