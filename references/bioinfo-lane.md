# Bioinfo Lane

Use this lane when the user asks about TCGA/GEO, bulk RNA-seq, microarray, single-cell, Mendelian randomization, immune microenvironment, enrichment, PPI, machine learning feature selection, or bioinformatics figures.

## Data Intake Safeguards

- Prefer public accession IDs, synthetic examples, or de-identified matrices for discussion.
- Do not expose local file paths, private sample IDs, or unpublished cohort labels in public outputs.
- Record whether the object is raw counts, normalized expression, scaled data, marker table, DEG table, or ranked gene list.

## First Response Pattern

Return:

1. **Data lane**: TCGA, GEO, local matrix, single-cell object, GWAS summary, DEG table, or already-processed results.
2. **Minimum route**: only the steps needed for the current goal.
3. **Key decisions**: grouping, normalization, covariates, batch correction, annotation, thresholds.
4. **Figures**: 3-6 expected figures for the route.
5. **Validation**: external cohort, sensitivity check, or biological plausibility check.

## Route Map

| Input | Route | Typical outputs |
|---|---|---|
| TCGA expression + clinical | phenotype harmonization, tumor/normal or risk grouping, survival, immune/TME, validation | survival curves, heatmap, immune boxplots, clinical correlation |
| GEO microarray matrix | platform annotation, normalization check, group mapping, limma DEG, enrichment | PCA/boxplot, volcano, heatmap, GO/KEGG dotplot |
| Bulk RNA-seq counts | QC, normalization, design matrix, DESeq2/edgeR/limma-voom, enrichment | QC plots, MA/volcano, pathway plots |
| Single-cell object | QC, filtering, integration, clustering, annotation, markers, cell-state/TME analysis | UMAP, marker dotplot, composition, pathway score |
| DEG table only | filter, annotate, enrichment, PPI or figure pack | GO/KEGG, GSEA, network, figure captions |
| GWAS summary | instrument selection, harmonization, MR, sensitivity, reporting | forest, scatter, leave-one-out, funnel |

## Oncology Defaults

- Treat tumor purity, batch effects, stage, and immune/stromal composition as major confounders.
- For gastric cancer, consider TCGA-STAD, GEO validation, and single-cell references when the question involves TME.
- Avoid claiming mechanism from correlation-only expression analysis.
- Prefer a small number of biologically coherent figures over a giant pipeline dump.

## Figure Pack Suggestions

For TCGA gastric cancer:

- Cohort/sample overview.
- Expression or signature distribution.
- Survival curve with at-risk table when possible.
- Clinical correlation heatmap or forest plot.
- Immune/TME comparison.
- Pathway enrichment result.

For single-cell gastric cancer:

- UMAP with cell types.
- Marker gene dotplot.
- Cell proportion comparison.
- TME interaction/pathway score panel.
- Key gene expression by cell type.

## Bioinformatics Guardrails

- Record dataset accession, download date, version, and preprocessing state.
- Never mix normalized expression and raw counts without documenting the route.
- Do not reuse hardcoded paths from someone else's scripts.
- Keep raw data, scripts, figures, and reports in separate project folders.
- For public figure generation, use simulated or public data unless the user confirms de-identification.
- For GSEA/enrichment plots, report ranked list construction, gene set source/version, NES or effect direction, adjusted p-value threshold, and the meaning of dot size or color.
