<div align="center">

**Skill Atelier · 13 public Agent Skills**

[中英文首发 / Bilingual Launch](https://sushuqiong.github.io/agent-skills-showcase/launch-2026-12.html) · [完整作品集 / Explore the Collection](https://sushuqiong.github.io/agent-skills-showcase/)

</div>

---

<p align="center">
  <img src="assets/repo-cover.svg" alt="Medical Research AI Navigator cover" width="100%" />
</p>

<h1 align="center">Medical Research AI Navigator</h1>

<p align="center">
  <b>A three-lane Codex skill for medical research planning: statistics, bioinformatics, and paper-ready outputs.</b>
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/Codex-Skill-0F766E?style=for-the-badge">
  <img alt="Research" src="https://img.shields.io/badge/Medical-Research-2563EB?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge">
</p>

## Why This Exists

Medical researchers often do not need another giant tutorial dump. They need a way to turn a messy research idea into the next useful route: learn the right background, choose a statistical or bioinformatics workflow, and package the result into a thesis or manuscript.

`med-research-ai-navigator` is a route-first skill for medical PhD and biomedical research workflows. It is built for clinical statistics, oncology bioinformatics, TCGA/GEO, single-cell analysis, AI-assisted research tools, reproducible planning, and paper writing.

It is deliberately conservative with private data: the skill should work from public data, simulated examples, schemas, aggregate summaries, or de-identified local files, and it should avoid exposing machine-specific paths or private research identifiers in public outputs.

## Three-Lane Workbench

| Lane | Best for | Typical output |
|---|---|---|
| `statistics-lane` | clinical datasets, regression, survival, diagnostic/prognostic models, missingness | analysis plan, model choice, Table 1, effect estimates, sensitivity checks |
| `bioinfo-lane` | TCGA/GEO, bulk RNA-seq, single-cell, MR, enrichment, TME/immune analysis | data route, preprocessing decisions, figure panel plan, validation notes |
| `paper-lane` | opening reports, methods, result wording, figure captions, discussion, thesis/manuscript structure | claim-evidence-risk map, section outline, methods/caption skeleton |

```mermaid
flowchart LR
  A["Medical research idea"] --> B{"Route first"}
  B --> C["statistics-lane<br/>clinical design + models"]
  B --> D["bioinfo-lane<br/>omics + tumor workflows"]
  B --> E["paper-lane<br/>methods + figures + writing"]
  C --> F["Research checks"]
  D --> F
  E --> F
  F --> G["Next artifact"]
```

## Quick Start

Install or copy the folder into your Codex skills directory:

```text
~/.codex/skills/med-research-ai-navigator
```

Then ask Codex:

```text
Split my gastric cancer research idea into statistics-lane, bioinfo-lane, and paper-lane.
```

```text
I have a TCGA gastric cancer expression matrix. Plan the statistics, bioinformatics, and paper-output route.
```

```text
I only want to strengthen the clinical statistics foundation. Do not overload me with tools.
```

```text
How should I combine Codex, MCP, and Agent Skills for medical research?
```

## What Makes It Different

- It starts with routing, not with a fixed pipeline.
- It treats statistics, bioinformatics, and paper writing as connected but separate lanes.
- It includes privacy and originality guardrails by default.
- It asks for the minimum safe data context before proposing an analysis route.
- It is designed for medical doctoral research tasks rather than generic AI learning.
- It can hand off to more specialized local skills when the question becomes concrete.

## Quality Gates

Before turning a plan into public output, check:

- Data privacy: no PHI, credentials, local machine paths, private filenames, or raw clinical tables.
- Method fit: outcome type, cohort definition, model assumptions, and validation route are explicit.
- Reproducibility: dataset source/version, preprocessing state, software, and figure inputs are recorded.
- Claim boundary: exploratory, associative, predictive, or causal language is clearly separated.

## Repository Contents

| Path | Purpose |
|---|---|
| `SKILL.md` | Main Codex skill instructions and trigger logic |
| `agents/openai.yaml` | Skill UI metadata |
| `references/statistics-lane.md` | Clinical statistics lane |
| `references/bioinfo-lane.md` | Tumor bioinformatics and omics lane |
| `references/paper-lane.md` | Thesis/manuscript/report lane |
| `references/routing.md` | Task triage and three-lane routing |
| `references/tool-map.md` | AI tools, MCP, agent workbench, local stack |
| `references/originality-safety.md` | Privacy, research integrity, and originality rules |

## Privacy and Research Integrity

This skill is for research planning support, not clinical diagnosis or treatment advice. Do not provide PHI, patient identifiers, credentials, API keys, or raw hospital tables. For local clinical data, de-identify first and keep data local unless compliance requirements explicitly allow otherwise.

The content is original workflow guidance. It may be inspired by general AI-tool learning categories, but it does not copy tutorial prose, prompts, or repository structure from external resources.

## Suggested Topics

`medical-research` | `clinical-statistics` | `bioinformatics` | `ai-in-medicine` | `codex-skill` | `research-workflow` | `single-cell` | `tcga` | `scientific-writing` | `research-tools`
