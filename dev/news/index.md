# Changelog

## mlr3cmprsk (development version)

- doc: improve documentation for task generator and sim_cmprsk().

## mlr3cmprsk 0.0.9

CRAN release: 2026-12-17

- Raised the minimum required version of `mlr3misc` to 0.24.0.
- feat: `PredictionCompRisks` now requires a named `times` list upon
  initialization, exposed as `$times` and stored as an attribute of
  prediction data and exported tables; `$cif` adds time points as column
  names without changing the stored CIF matrices, and
  filtering/combining predictions, conversions, and scoring, use each
  cause’s specific numeric grid.
- feat:
  [`assert_cif_list()`](https://mlr3cmprsk.mlr-org.com/dev/reference/assert_cif_list.md)
  accepts a `times` list argument now.
- BREAKING CHANGE:
  [`as_prediction_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  no longer accepts `data.frame` or `data.table` inputs. Supply a named
  list containing `row_ids`, `truth`, `cif`, and `times`, or construct a
  `PredictionCompRisks` directly.
- feat: `PredictionCompRisks` now supports optional upstream predictions
  through the inherited `$raw` field.
- feat:
  [`align_cifs()`](https://mlr3cmprsk.mlr-org.com/dev/reference/align_cifs.md)
  is now exported to align validated CIF matrices on a common time grid
  (for use outside this package).
- fix: `cmprsk.aalen` now supports all feature types and has the
  `"featureless"` property, so it no longer fails as a fallback learner
  on tasks with `character`, `ordered`, `POSIXct`, or `Date` features.
- feat: `cmprsk.aalen` and `cmprsk.fg` now return CIF matrices on
  separate event-time grids for each cause. Both learners use a zero-CIF
  anchor at time 0 for causes without training events.
- fix: `TaskCompRisks` now checks upon construction that the time column
  is numeric, non-negative, finite, and free of missing values, instead
  of failing later during training or scoring.
- `cmprsk.ibs` now exposes its effective integration grid through
  `$eval_times(prediction)`.

## mlr3cmprsk 0.0.8

- fix:
  [`assert_cif_list()`](https://mlr3cmprsk.mlr-org.com/dev/reference/assert_cif_list.md)
  was simplified to accepts arbitrary cause names or codes
  (`causes = NULL` skips list-name validation).
- test:
  [`as_task_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_task_cmprsk.md)
  now has coverage for warnings about infinite feature values
  ([\#3](https://github.com/mlr-org/mlr3cmprsk/issues/3)).
- test:
  [`default_fallback()`](https://mlr3.mlr-org.com/reference/default_fallback.html)
  now has coverage for errors on unsupported prediction types
  ([\#3](https://github.com/mlr-org/mlr3cmprsk/issues/3)).
- feat:
  [`sim_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/sim_cmprsk.md)
  and `tgen("cmprsk")` simulate competing risks data with cause-specific
  Weibull hazards, numerical features, and independent censoring,
  defaulting to constant hazards
  ([\#23](https://github.com/mlr-org/mlr3cmprsk/issues/23)).
- feat: added 3 new competing risk datasets from `survival` R package
  via [`tsk()`](https://mlr3.mlr-org.com/reference/mlr_sugar.html):
  `hoel`, `mgus2`, and `transplant`, with documented event definitions
  and preprocessing.
- fix: The `pbc` task now retains the original follow-up times in days
  instead of converting them to months.
- feat: Improvements in `TaskCompRisks` API: `$causes` replaces
  `$cmp_events`, we added `$n_causes`, `$cause_names`, `$event_counts()`
  and a better `$print()`. Lots of refactoring as this affects the
  `PredictionCompRisks`/`PredictionDataCompRisks` interface among
  others. The descriptive cause names are derived from the native
  `states` attribute of the task’s `Surv` response, preserving them
  through filtering, combining, and object conversion.

## mlr3cmprsk 0.0.7

- fix:
  [`as_prediction_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  now errors when per-observation CIF vectors of the same cause differ
  in length or time names, instead of silently recycling values.
- fix: `LearnerCompRisks` can now predict on an empty set of row ids,
  e.g. `learner$predict(task, row_ids = integer())`, returning an empty
  `PredictionCompRisks` that retains the task’s causes.
- fix: `PredictionCompRisks` now supports measurement weights (task
  column role `weights_measure`) and `extra` learner data, so
  `$predict()` no longer fails on tasks with measurement weights. Both
  are kept when filtering, combining, and converting predictions to a
  `data.table`.
- fix: `TaskCompRisks` now reads the event column through the public
  `DataBackend` interface, so tasks can be constructed from any backend,
  such as `DataBackendCbind`.
- fix: [`c()`](https://rdrr.io/r/base/c.html) on
  `PredictionDataCompRisks` objects now preserves the `PredictionData`
  class, so the combined data works with
  [`as_prediction_data()`](https://mlr3.mlr-org.com/reference/as_prediction_data.html)
  and other mlr3 generics.
- fix:
  [`as_prediction_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  no longer converts a `data.frame` input to a `data.table` by
  reference.
- fix:
  [`as_task_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_task_cmprsk.md)
  now derives the default task id with
  [`deparse1()`](https://rdrr.io/r/base/deparse.html), so multi-line
  input expressions no longer fail the id validation.
- fix: Unloading the package preserves unrelated hooks and tolerates
  dictionary entries that have already been removed.
- fix: `cmprsk.auc`, `cmprsk.brier`, and `cmprsk.ibs` now resolve cause
  weights before scoring and skip zero-weight causes. Event-frequency
  weights warn for absent causes and return `NA` if no events are
  observed.
- feat: `cmprsk.auc`, `cmprsk.brier`, and `cmprsk.ibs` now identify the
  affected causes when warning about non-finite scores.
- feat: `cmprsk.auc`, `cmprsk.brier`, and `cmprsk.ibs` can now warn when
  scoring requires constant CIF extrapolation after a cause’s final
  prediction anchor.
- feat: `cmprsk.auc` now explicitly rejects scoring times beyond the
  maximum test-set follow-up, following the behavior of the Brier score.
- feat: `cmprsk.ibs` now defaults to 100 equally spaced integration
  points from 0 to the 90th percentile of test-set follow-up. New
  parameters `ntimes`, `t_max`, and `t_quantile` control the automatic
  grid size and horizon, using test-set outcomes only. Horizons
  exceeding the maximum test-set follow-up are reduced with a warning
  before constructing exactly `ntimes` points.
- feat: [`print()`](https://rdrr.io/r/base/print.html) for
  `PredictionDataCompRisks` now shows the number of observations, all
  defined causes, and the CIF time point count for each cause in one
  line ([\#42](https://github.com/mlr-org/mlr3cmprsk/issues/42)).
- feat: CIF sum and extrapolation diagnostics are now disabled by
  default. Enable them package-wide with
  `options(mlr3cmprsk.warn_cif_sum = TRUE, mlr3cmprsk.warn_cif_extrapolation = TRUE)`;
  warnings and errors affecting score validity remain enabled.
- refine doc: better learner and measure examples

## mlr3cmprsk 0.0.6

- Added `MeasureCompRisksIntegratedBrierScore` (`msr("cmprsk.ibs")`) via
  `RiskRegression`. This is now the main measure for prediction error in
  the package.
- Added config files for code formatting and for AI agents.
- Raised the minimum required versions of `mlr3` to 1.8.0 and `mlr3misc`
  to 0.23.0. ([\#22](https://github.com/mlr-org/mlr3cmprsk/issues/22))
- [`as_prediction_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  now accepts named lists of prediction data.
- [`assert_cif_list()`](https://mlr3cmprsk.mlr-org.com/dev/reference/assert_cif_list.md)
  is now exported for validating lists of cumulative incidence matrices.
- fix: `cmprsk.fg` parameter `cengroup` allows now for vector input.
- fix: `TaskCompRisks` now checks that the event column has 1,2,…,K
  ordered integer-like numbers for the causes.
- feat: more tests, refactoring, better assertions and expectations,
  better documentation across the package.
- fix: `TaskCompRisks$filter()` now errors when row filtering leaves
  fewer than two competing events and gives a warning if less causes
  than before remain.
- fix:
  [`check_prediction_data()`](https://mlr3.mlr-org.com/reference/PredictionData.html)
  was called (indirectly) twice after a learner finished its
  `.predict()` call, which was not required.

## mlr3cmprsk 0.0.5

- Refactored `MeasureCompRisksAUC`, added `cause_weights` parameter,
  renamed `time_horizon` to `time`
- Added parameter tests for AJ and FG learners
- Added more tests =\> \>80% code coverage
- Added `MeasureCompRisksBrierScore`, i.e. `msr("cmprsk.brier")` for
  fixed time point prediction error evaluation
- Use `survdistr` from CRAN

## mlr3cmprsk 0.0.4

- Added `LearnerCompRisksFineGray` via `cmprsk` R package
- Refactor `merge_cifs()` to
  [`align_cifs()`](https://mlr3cmprsk.mlr-org.com/dev/reference/align_cifs.md)
- Added test coverage report + badge
- Added example in `README`

## mlr3cmprsk 0.0.3

- Added `missings`, `importance`, and `selected_features` properties to
  `cmprsk.aalen`.
- Added support for `native_model()` in `cmprsk.aalen`
- CIF predictions for `cmprsk.aalen` are now at unique event times (rest
  can be constantly interpolated).
- Minimum required `mlr3` version is now `1.4.0`.
- Added a noise feature to autotest tasks for improved testing.
- Improved documentation.

## mlr3cmprsk 0.0.2

- Use new `interp_cif()` function to interpolate CIF curves from
  `survdistr@0.0.2`

## mlr3cmprsk 0.0.1

- Initial transfer and update of code from `mlr3proba`.
- Fix compatibility with `mlr3` (1.3.0).
