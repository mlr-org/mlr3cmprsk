# mlr3cmprsk: Competing Risks Machine Learning for 'mlr3'

Extends 'mlr3' to support machine learning with right-censored competing
risks outcomes. Provides task, learner, prediction, and measure
interfaces for model training, resampling, benchmarking, and evaluation.
The built-in learners use the Aalen-Johansen estimator from 'survival'
and the Fine-Gray subdistribution hazards model from 'cmprsk'. Includes
performance measures computed with 'riskRegression', example datasets
from 'survival', and a competing risks simulator based on Beyersmann et
al. (2009) [doi:10.1002/sim.3516](https://doi.org/10.1002/sim.3516) .

## Package Options

The following options control optional predicted CIF diagnostics and
default to `FALSE`. Set them with
[`options()`](https://rdrr.io/r/base/options.html) to enable diagnostics
package-wide.

- `mlr3cmprsk.warn_cif_sum`: Warn with class
  `Mlr3WarningCIFSumExceedsOne` when predictions contain cause-specific
  CIFs whose sum exceeds 1 (allowing numerical tolerance). Predictions
  are retained without changing their probabilities. Enable by using
  `options(mlr3cmprsk.warn_cif_sum = TRUE)`.

- `mlr3cmprsk.warn_cif_extrapolation`: Warn with class
  `Mlr3WarningCIFExtrapolation` when a measure evaluates times after a
  scored cause's final CIF anchor. CIFs are constantly extrapolated
  after the final anchor. One warning lists all affected causes per
  scoring call. Enable by using
  `options(mlr3cmprsk.warn_cif_extrapolation = TRUE)`.

## See also

Useful links:

- <https://mlr3cmprsk.mlr-org.com>

- <https://github.com/mlr-org/mlr3cmprsk>

- Report bugs at <https://github.com/mlr-org/mlr3cmprsk/issues>

## Author

**Maintainer**: John Zobolas <bblodfon@gmail.com>
([ORCID](https://orcid.org/0000-0002-3609-8674))

Authors:

- John Zobolas <bblodfon@gmail.com>
  ([ORCID](https://orcid.org/0000-0002-3609-8674))

- Marc Becker <marcbecker@posteo.de>
  ([ORCID](https://orcid.org/0000-0002-8115-0400))

- Andreas Bender <bender.andreas@lmu.de>
  ([ORCID](https://orcid.org/0000-0001-5628-8611))

Other contributors:

- Andrzej Galecki <agalecki@umich.edu>
  ([ORCID](https://orcid.org/0000-0003-1542-4001)) \[contributor\]
