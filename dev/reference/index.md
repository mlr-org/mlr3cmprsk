# Package index

## Package

- [`mlr3cmprsk`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr3cmprsk-package.md)
  [`mlr3cmprsk-package`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr3cmprsk-package.md)
  : mlr3cmprsk: Competing Risks Machine Learning for 'mlr3'

## Building Blocks

- [`TaskCompRisks`](https://mlr3cmprsk.mlr-org.com/dev/reference/TaskCompRisks.md)
  : Competing Risks Task
- [`LearnerCompRisks`](https://mlr3cmprsk.mlr-org.com/dev/reference/LearnerCompRisks.md)
  : Competing Risks Learner
- [`PredictionCompRisks`](https://mlr3cmprsk.mlr-org.com/dev/reference/PredictionCompRisks.md)
  : Prediction Object for Competing Risks
- [`MeasureCompRisks`](https://mlr3cmprsk.mlr-org.com/dev/reference/MeasureCompRisks.md)
  : Competing Risks Measure

## Competing Risks Tasks

- [`mlr_tasks_hoel`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_tasks_hoel.md)
  : Mouse Cancer Competing Risks Task
- [`mlr_tasks_mgus2`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_tasks_mgus2.md)
  : Monoclonal Gammopathy Competing Risks Task
- [`mlr_tasks_pbc`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_tasks_pbc.md)
  : Primary Biliary Cholangitis Competing Risks Task
- [`mlr_tasks_transplant`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_tasks_transplant.md)
  : Liver Transplant Waiting List Competing Risks Task

## Competing Risks Simulation

- [`mlr_task_generators_cmprsk`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_task_generators_cmprsk.md)
  [`TaskGeneratorCompRisks`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_task_generators_cmprsk.md)
  : Competing Risks Task Generator
- [`sim_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/sim_cmprsk.md)
  : Simulate competing risks data

## Competing Risks Learners

- [`mlr_learners_cmprsk.aalen`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_learners_cmprsk.aalen.md)
  [`LearnerCompRisksAalenJohansen`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_learners_cmprsk.aalen.md)
  : Aalen Johansen Competing Risks Learner
- [`mlr_learners_cmprsk.fg`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_learners_cmprsk.fg.md)
  [`LearnerCompRisksFineGray`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_learners_cmprsk.fg.md)
  : Fine-Gray Competing Risks Learner

## Competing Risks Measures

- [`mlr_measures_cmprsk.auc`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.auc.md)
  [`MeasureCompRisksAUC`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.auc.md)
  : AUC(t) Competing Risks Measure
- [`mlr_measures_cmprsk.brier`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.brier.md)
  [`MeasureCompRisksBrierScore`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.brier.md)
  : Brier Score Competing Risks Measure
- [`mlr_measures_cmprsk.ibs`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.ibs.md)
  [`MeasureCompRisksIntegratedBrierScore`](https://mlr3cmprsk.mlr-org.com/dev/reference/mlr_measures_cmprsk.ibs.md)
  : Integrated Brier Score Competing Risks Measure

## Converters

- [`as_prediction_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  [`as_prediction(`*`<PredictionDataCompRisks>`*`)`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_prediction_cmprsk.md)
  : Convert to a Competing Risk Prediction
- [`as_task_cmprsk()`](https://mlr3cmprsk.mlr-org.com/dev/reference/as_task_cmprsk.md)
  : Convert to a Competing Risks Task

## Helpers

- [`align_cifs()`](https://mlr3cmprsk.mlr-org.com/dev/reference/align_cifs.md)
  : Align CIF matrices on a common time grid
- [`assert_cif_list()`](https://mlr3cmprsk.mlr-org.com/dev/reference/assert_cif_list.md)
  : Assert a List of Cumulative Incidence Matrices
