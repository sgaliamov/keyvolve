# Finger balance targets in percentage points

Status: implemented directly on 2026-11-27. `cargo test`: 244 passed, 3 ignored; `cargo clippy`: passed. Article and historical CSVs unchanged.

## Goal

Make target values for per-finger left/right balances match the signed percentage-point differences displayed in CSV. Retain current definitions for aggregate hand imbalances and other metrics.

## Behavior before migration

- `ScoreResult::{pinky,ring,middle,index_inner,index_outer}_balance()` compute `(left_effort - right_effort) / (left_effort + right_effort) * 100`.
- `ScoreResult::{pinky,ring,middle,index}_row_switch_balance()` compute the same expression over raw finger row-switch costs.
- CSV `column_balance` reports `(left_column_effort / total_effort - right_column_effort / total_effort) * 100` for each column.
- CSV `finger_row_switch_balance` reports `(left_finger_row_switch_cost / left_finger_presses - right_finger_row_switch_cost / right_finger_presses) * 100` for each finger.
- Both `ScoreResult::breakdown()` and `evaluator::penalty::terms()` consume the public balance methods. Changing those methods should make penalty diagnostics consistent with the corresponding CSV reports.
- `ikeya.yaml` currently sets five effort-balance limits to 10 and four row-switch-balance limits to 5; those units will change.

## Proposed behavior

1. For each of the five effort balances, return `100 * (left_column_effort[i] / total_effort - right_column_effort[i] / total_effort)` in percentage points. If total effort is zero, keep zero as the result.
2. For each of the four finger row-switch balances, return `100 * (left_finger_row_switch_cost[i] / left_finger_press_count[i] - right_finger_row_switch_cost[i] / right_finger_press_count[i])`. Counts merge both index columns. A zero per-finger count contributes a zero rate, as in existing ratio helpers.
3. Preserve signed direction (positive means larger left share/rate), public metric names, CSV schema, and `Target` evaluation semantics. `type: max` continues to use absolute deviation.
4. Keep `effortsImbalance`, `handsImbalance`, `rowSwitchImbalance`, `rollImbalance`, `streakImbalance`, `homeRowBalance` unchanged.

## Implementation tasks for dev agent (after approval)

1. In `src/models/score.rs`, reuse existing mirrored difference helpers or factor a shared helper so each public balance method and both grouped CSV fields use the same arithmetic. Update doc comments to say percentage-point difference, not relative imbalance.
2. Check consistency in `src/evaluator/penalty.rs` and `ScoreResult::breakdown()`, ensuring both use exactly the same new numbers.
3. Update the nine target limits and comments in `ikeya.yaml`: start at `value: 2` percentage points for each and retain existing weights. This is the scale of the existing soft penalty, not a penalty-free band.
4. Update `docs/evaluation/penalty.md` formulas and examples. Check other references to per-finger balance semantics in docs and source comments. No changes to the post unless explicitly requested.
5. Replace existing relative-balance tests in `src/models/score.rs`; add cases for tiny counts/rates, asymmetric per-finger press counts, zero denominators, sign reversal under mirroring, and exact consistency between public methods, CSV grouped values, and both penalty paths. Check config deserialize and any integration tests that encode old numerical values.
6. Validate with `cargo test` and `cargo clippy` when execution tools are available; report tests that could not be run. Re-score saved layouts before using old fitness values for comparisons; do not overwrite historical CSV data without authorization.

## Approved decisions

- Change all five effort balances and all four row-switch balances.
- Start all nine configured limits at 2 percentage points; keep weights unchanged.
- Keep metric names and CSV schema. Document the unit change and the need to re-score before comparing fitness.


Dev agent: implement tasks 1-6 using the approved decisions above. When checking mirror symmetry, verify that per-column press counts swap along with row-switch costs: they are the denominators for the new rates. Leave the article and historical CSVs untouched. Report validation results.
