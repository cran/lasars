# lasars 0.1.0
## Initial release
* Initial CRAN submission.
* Provides functions for 'lasars' package to run and generate likelihoods for the 'lasars' and 'latstat' models, as well as making priors and generating posterior predictive data.
* Includes example data and vignettes.


# lasars 0.1.1
## Resubmission
* Addressed CRAN reviewer comments:
  - Changed examples to donttest.
  - Removed print() call in gen_pp_data.
  - Corrected DESCRIPTION metadata.
* Added pmwg fitted object to data library for use in examples
* Fixed author names

# lasars 0.1.2
## Resubmission
* Addressed CRAN reviewer comments:
  - Changed examples to donttest.
  - Removed print() call in gen_pp_data.
  - Corrected DESCRIPTION metadata.
* Added pmwg fitted object to data library for use in examples
* Fixed author names

# lasars 0.2.1
##Bug Fixes
* Fixed a big in `lasars_ll_func()` where `directionPref` was a positive shift to thresholds for surveys with an even number of response options. `directionPref` is now a negative shift for all survey instruments.
* Fixed an issue where reverse-scored items were not reverse-scored when `est_directPref = FALSE` in `run_lasars()`. Reverse-scored items are now always handled when `direction_colname` and `rev_score_id` are supplied, regardless of whether the directional response-style parameter is estimated.
* Added a warning when reverse-scored items are supplied with `est_directPref = FALSE`, recommending estimation of `directionPref` to model directional response-style effects.
* Fixed a bug in `latstat_ll_func()` affecting analyses with three response options. Cutpoint generation now correctly handles 3-point scales.
* Added validation to `latstat_ll_func()` to prevent use with binary response scales (`resp_opts < 3`), which are not currently supported.
* Fixed a bug in `latstat_ll_func(sample = TRUE)` that caused posterior predictive data generation to fail when no `direction_colname` was supplied.
* Fixed an off-by-one indexing error in `gen_pp_data()` that could cause posterior predictive samples to include the final adaptation-stage iteration rather than sampling exclusively from the PMwG sample stage
