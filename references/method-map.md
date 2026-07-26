# Method Map

Use this file for statistics and bioinformatics route selection.

## Clinical Statistics Route

Start with the estimand:

- Exposure/intervention, outcome, covariates, time zero, follow-up, inclusion/exclusion criteria.
- Outcome type: continuous, binary, count, time-to-event, repeated measures, ordinal, diagnostic accuracy.
- Study purpose: description, association, prediction, causal inference, diagnostic/prognostic model, validation.

Default method mapping:

- Continuous outcome: linear model or robust/nonparametric summary when assumptions fail.
- Binary outcome: logistic regression with effect size and confidence interval.
- Time-to-event outcome: Kaplan-Meier for description, Cox model for adjusted association, competing-risk methods when relevant.
- Repeated measures: mixed models or GEE depending on subject-level structure.
- Prediction: train/validation split or resampling, calibration, discrimination, decision curve when clinically relevant.

Always check missingness, duplicates, impossible values, units, date logic, imbalance, confounding, overfitting, and whether results are exploratory.

Quality gates:

- Confirm time zero, inclusion/exclusion criteria, and unit of analysis before modeling.
- For regression, check event count, sparse categories, collinearity, and nonlinear effects when relevant.
- For survival models, check censoring patterns and proportional hazards.
- For prediction models, report calibration and validation, not only discrimination.
- For causal language, require a design rationale and a confounding strategy before naming effects causal.

## Bioinformatics Route

Start with data form:

- Bulk RNA-seq counts: QC, normalization, design matrix, differential expression, enrichment, visualization.
- Microarray/GEO matrix: platform annotation, batch check, normalization status, group definition, limma-style comparison.
- TCGA processed matrix: harmonize phenotype, tumor/normal grouping, survival metadata, immune/TME modules, validation plan.
- Single-cell object: QC, filtering, normalization, integration/batch correction, clustering, annotation, marker genes, cell-cell or pathway modules.
- GWAS/MR: exposure/outcome source, ancestry, sample overlap, harmonization, instrument strength, sensitivity analysis.

Common oncology downstream lanes:

- Tumor vs normal or risk group differential analysis.
- Pathway enrichment and gene set scoring.
- Immune microenvironment: immune cell scores, checkpoints, stromal/immune signatures, TME interpretation with caution.
- Survival and clinical correlation: pre-specify cutpoints or use robust sensitivity checks.
- External validation: GEO/ICGC/other cohort if available.

Quality gates:

- Record accession, download date, genome/build or platform annotation, and preprocessing status.
- Keep raw counts, normalized matrices, metadata, scripts, and figures separated.
- For enrichment, state gene universe/ranked list, method, database/version, and multiple-testing threshold.
- For single-cell, report QC thresholds, integration choice, annotation evidence, and batch/sample structure.
- For public demos, use public or simulated data unless de-identification has been confirmed.

## Gastric Cancer Defaults

For gastric cancer projects, consider:

- Histology and stage heterogeneity.
- Tumor purity and immune/stromal confounding.
- Treatment context if using clinical outcomes.
- Infection/inflammation background when biologically relevant.
- Validation across TCGA-STAD, GEO cohorts, and single-cell references when possible.

Do not overclaim mechanistic causality from expression correlation alone.
