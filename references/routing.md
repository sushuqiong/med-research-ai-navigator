# Routing Guide

Use this file to classify the user's request and choose the smallest useful route.

## Privacy Preflight

Before choosing a route, classify the data context:

- **Public/simulated**: proceed and record source/version.
- **De-identified private**: use schemas, summaries, and local analysis; avoid row-level examples in replies.
- **Identifiable or uncertain private**: ask for de-identification or aggregate summaries before analysis.
- **Public release**: remove local paths, usernames, private project labels, temporary artifacts, and institutional identifiers.

## Lane Table

| Lane | Use when the user asks about | Default output |
|---|---|---|
| Learning/navigation | what to learn, where to start, which field/tool matters | staged learning path, priority map, skip list |
| Clinical statistics | study design, cohort, outcomes, regression, survival, diagnostic tests, power, missingness | analysis plan, variable map, model choices, assumptions |
| Bioinformatics | GEO/TCGA, bulk RNA-seq, single-cell, MR, enrichment, immune microenvironment, omics figures | data route, preprocessing decisions, downstream modules, figure list |
| AI tooling | Codex, Claude Code, OpenCode, Nimbalyst, MCP, skills, automation, local knowledge management | tool stack, role assignment, safety rules, setup checklist |
| Figures/reporting | paper figures, PPT, graphical abstract, visual workflow, result page | figure panel plan, data-to-visual mapping, export checklist |
| Paper/thesis writing | opening report, methods, captions, literature review, response to reviewers | outline, methods skeleton, claim-evidence-risk table |

## Three-Lane Workbench Shortcut

When the user wants a "personal research workbench", split the answer into:

- **statistics-lane**: clinical question, variables, models, assumptions, tables, sensitivity checks.
- **bioinfo-lane**: dataset route, preprocessing, omics methods, validation, figure panel plan.
- **paper-lane**: opening report, manuscript logic, methods text, captions, limitations.

For mixed medical research projects, make one lane primary and treat the other two as supporting lanes. Example: a TCGA gastric cancer project is usually bioinfo-lane primary, statistics-lane for survival/clinical modeling, and paper-lane for methods/results packaging.

## Minimum Safe Output

For any nontrivial request, include:

- Primary lane and supporting lanes.
- Data privacy class.
- Three to seven next actions.
- One immediate artifact: analysis plan, variable map, figure panel list, methods skeleton, or reading queue.
- One caution that limits overclaiming.

## Route Selection Rules

- If the user is unsure what to do, start with learning/navigation and produce a short priority plan.
- If data exists, identify data type first: clinical table, expression matrix, count matrix, single-cell object, GWAS summary statistics, images, PDFs, or literature corpus.
- If the task mixes learning and analysis, give a two-track answer: "learn just enough" plus "do the analysis route."
- If the user asks for tools, map tools to tasks instead of ranking tools generally.
- If a request is paper-facing, include reproducibility and methods reporting from the start.

## Minimal Clarifying Questions

Ask only when the route would change:

- Disease or research field?
- Data type and source?
- Exploratory or confirmatory?
- Desired artifact: reading plan, code, figure, methods, or manuscript text?
- Public dataset or local/private hospital data?

When a safe default exists, state the assumption and continue.
