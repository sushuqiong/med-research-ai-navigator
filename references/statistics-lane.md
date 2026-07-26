# Statistics Lane

Use this lane when the user asks about clinical statistics, epidemiology, cohort design, regression, survival analysis, diagnostic/prognostic modeling, sample size, missingness, or statistical reporting.

## Data Intake Safeguards

- Work from a data dictionary, schema, aggregate summary, or de-identified local file when possible.
- Do not ask the user to paste row-level identifiable records.
- If variables imply dates, hospital identifiers, addresses, phone numbers, or patient IDs, ask for safe recoding before analysis.
- Keep a clear boundary between planning advice and clinical decision support.

## First Response Pattern

Return:

1. **Research question**: exposure, outcome, population, index time, follow-up.
2. **Data structure**: unit of analysis, sample size, repeated measures, censoring, clustering.
3. **Primary model**: one recommended method with a short reason.
4. **Checks**: assumptions, missingness, confounding, multiplicity, sensitivity.
5. **Output**: table/figure/methods text the user should produce next.

## Method Routing

| Research need | Preferred starting method | Must-check items |
|---|---|---|
| Group comparison | descriptive table plus appropriate test/effect size | balance, distribution, multiple testing |
| Binary outcome | logistic regression | event count, separation, calibration if predictive |
| Continuous outcome | linear model or robust alternative | residuals, transformation, influential points |
| Time-to-event | KM curve plus Cox model | censoring, proportional hazards, time zero |
| Diagnostic model | ROC plus calibration and decision curve | spectrum bias, threshold choice, validation |
| Prediction model | split/resampling plus calibration/discrimination | leakage, overfitting, external validation |
| Repeated measures | mixed model or GEE | within-subject correlation, missing pattern |
| Causal question | DAG-first design, propensity/IPW/IV only if justified | exchangeability, positivity, unmeasured confounding |

## Medical Reporting Standards

- Report effect size with confidence interval.
- State missing data handling explicitly.
- Avoid "significant/non-significant" as the only interpretation.
- Separate exploratory subgroup analysis from prespecified analysis.
- For clinical models, include calibration when possible, not only AUC.
- Mention software and package versions in methods when producing paper-ready text.

## Statistical Quality Gates

- Define time zero before survival or longitudinal analysis.
- State inclusion/exclusion criteria before Table 1.
- Choose covariates from clinical rationale, not only p-values.
- Treat missing data as a design issue, not a final-step cleanup.
- Label subgroup analyses as exploratory unless prespecified.

## Default Statistical Outputs

For a clinical dataset project, propose:

- Table 1: baseline characteristics.
- Figure 1: cohort flow or missingness map.
- Primary result table: adjusted effect estimates.
- Sensitivity table: alternative model or subgroup.
- Methods paragraph: cohort, variables, model, missingness, software.

## Questions to Ask Only When Needed

- Is the outcome binary, continuous, survival, repeated, or diagnostic?
- Is this exploratory or confirmatory?
- Are data public, simulated, or local hospital data?
- What is the minimum clinically meaningful effect, if known?
