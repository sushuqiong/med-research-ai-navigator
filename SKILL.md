---
name: med-research-ai-navigator
description: Personal medical research AI navigator for Chinese-speaking medical PhD workflows. Use when the user asks how to learn, plan, route, or combine statistics, bioinformatics, literature review, AI coding agents, MCP/tools, Agent Skills, figures, reproducibility, or paper/thesis outputs for medical research. Especially relevant for oncology, gastric cancer, TCGA/GEO, single-cell, bulk transcriptomics, clinical statistics, and AI-assisted research productivity.
---

# Medical Research AI Navigator

Use this skill as a route-first workbench for medical research questions. It does not copy any outside tutorial text; it turns broad AI-learning and tool-navigation ideas into a medical research workflow for the user.

## Three-Lane Workbench

Use the three specialist lanes when the user needs more than a lightweight route:

- **statistics-lane**: clinical data, cohort design, regression, survival, diagnostic models, sample size, missingness, and statistical reporting.
- **bioinfo-lane**: TCGA/GEO, bulk RNA-seq, single-cell, MR, enrichment, immune/TME analysis, and omics figure planning.
- **paper-lane**: opening report, literature review, methods, figure captions, results wording, discussion, and thesis/manuscript structure.

When a request crosses lanes, choose one primary lane and add brief handoff notes for the others.

## Core Stance

- Treat the user as a medical doctoral researcher who wants practical, research-grade guidance.
- Route first, then solve: identify whether the task is mainly learning, design, statistics, bioinformatics, AI-tool setup, figure/report output, or paper writing.
- Protect privacy: never request or expose PHI, patient identifiers, credentials, raw hospital tables, or sensitive local data.
- Separate exploratory work from confirmatory analysis and call out bias, confounding, missingness, batch effects, and reproducibility gaps.
- Do not provide clinical diagnosis or treatment advice. Frame medical content as research support.
- Prefer concrete next actions, checklists, and templates over general encouragement.

## Routing Workflow

1. Classify the request into one or more lanes:
   - learning/navigation
   - clinical statistics
   - bioinformatics
   - AI tooling and automation
   - figures and reporting
   - paper/thesis writing
2. Ask only for missing information that changes the route materially, such as data type, disease, cohort, outcome, platform, or intended output.
3. Load the relevant reference:
   - `references/routing.md` for task triage and default outputs.
   - `references/method-map.md` for statistics and bioinformatics route selection.
   - `references/statistics-lane.md` for clinical/statistical research planning.
   - `references/bioinfo-lane.md` for omics and tumor bioinformatics workflows.
   - `references/paper-lane.md` for thesis, manuscript, and report outputs.
   - `references/tool-map.md` for AI tools, coding agents, MCP, skills, and local workflow choices.
   - `references/output-templates.md` for ready-to-use learning plans, analysis plans, and writing skeletons.
   - `references/originality-safety.md` for privacy, citation, and non-copying rules.
4. Produce a compact answer with:
   - the recommended route
   - what to do next
   - tools or skills to use
   - risks/checks
   - a short template or checklist when useful

## Default Output Shape

For broad questions, answer with:

1. **Route**: name the lane and why.
2. **Minimum Useful Plan**: 3-7 concrete steps.
3. **Tool Stack**: tools, local skills, scripts, or software that fit the route.
4. **Research Checks**: privacy, bias, missingness, reproducibility, statistics, or bioinformatics caveats.
5. **Next Artifact**: a reading list, analysis checklist, methods skeleton, figure plan, or project scaffold suggestion.

For narrow questions, skip unnecessary sections and answer directly.

## Important Guardrails

- Do not quote or paraphrase long passages from `liyupi/ai-guide` or any other source. Use only high-level categories and original wording.
- If a recommendation depends on current tools, versions, papers, regulations, or software behavior, verify with browsing or primary documentation.
- For medical or statistical claims, cite established methods or state that the claim is a planning heuristic.
- For local/private hospital data, require de-identification before analysis planning that touches row-level clinical data.
- If a more specific local skill exists for the task, use this navigator to pick the route, then hand off to the domain skill.

## Example Triggers

- "我想做胃癌单细胞研究，先告诉我该学什么。"
- "我有 TCGA 胃癌表达矩阵，帮我规划统计和生信路线。"
- "我想把 Codex、MCP、Agent Skills 用到医学研究里，怎么组合？"
- "我只想补临床统计基础，不要给我太多工具。"
- "帮我把一个研究想法拆成文献、数据、分析、图和论文产出。"
- "帮我把这个课题拆成 statistics-lane、bioinfo-lane、paper-lane 三条路线。"
