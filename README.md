# Unplanned readmissions to paediatric intensive care in England: analysis code

Analysis code for: *Epidemiology of Unplanned Readmissions to Paediatric Intensive
Care within England: a retrospective cohort study* ([link to paper / DOI to be added])

**Status:** Repository under development. Imputation and log-binomial model code
will be added.

## Study definitions

- **Index admission:** a PICU admission preceding either an early (<48 hours) or
  late (48 hours to 7 days) unplanned readmission.
- **Unplanned admission:** an admission the unit was not expecting, which could not
  be delayed by more than 6 hours without adverse effects.

## Planned contents

| Folder / script | Purpose |
|---|---|
| `R/01_multiple_imputation.R` | Multiple imputation of missing covariates |
| `R/02_log_binomial_models.R` | Log-binomial models fitted to each imputed dataset |
| `data/` | Data dictionary and synthetic example data only |

## Data availability

This study used data from the Paediatric Intensive Care Audit Network (PICANet).
The patient-level data, including the imputed datasets, cannot be shared in this
repository because of data governance restrictions. Guidance on how to request
access to PICANet data is available at https://www.picanet.org.uk/data-requests/.

## Citation

[Paper citation to be added]

## Contact

[Evrim Anik]

## Licence

Code is released under the GPL-3.0 license.
