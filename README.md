# Erlin AI Water Management Assistant

## A Domain AI Agent for DMA Inspection Prioritization

**Author:** Mei-Chun Chen

**Affiliation:** Artificial Intelligence and Data Science, National Chung Hsing University, Taichung, Taiwan

## 1. Research Paper

[Read the Full Research Paper - MDPI Style (5 Pages)](./Erlin_AI_Water_Management_Assistant__A_Domain_AI_Agent_for_DMA_Inspection_Prioritization__1_%20%281%29.pdf)

## 2. Abstract

Water utility management requires transforming monitoring data into actionable inspection decisions. This research focuses on five District Metered Areas (DMAs) managed by the Erlin Operations Office of Taiwan Water Corporation.

The proposed system integrates a Chinese-language AI Agent, statistical analysis tools, and domain-specific water management rules to provide explainable and traceable inspection recommendations.

Each DMA is evaluated using its preceding 28-day minimum night flow baseline, robust z-scores, and five statistical scoring methods.

Evaluation is planned using 1,210 daily records, synthetic anomaly injection, ablation studies, 30 question-answering tests, usability testing, and field inspection feedback.

## 3. Research Objectives

- Develop a domain-specific AI Agent.
- Establish explainable DMA inspection priorities.
- Integrate statistical methods and domain knowledge.
- Support human decision-making and field inspection.

## 4. Research Methodology

- 28-day historical baseline
- Minimum Night Flow (MNF)
- Robust Z-score and MAD
- Five-method statistical scoring
- EWMA and CUSUM
- Domain-specific water management rules

## 5. System Architecture

```mermaid
flowchart TD
    A[User Query] --> B[AI Agent Planner]
    B --> C[Data Retrieval]
    C --> D[Statistical Analysis]
    D --> E[Domain Knowledge and Rules]
    E --> F[Inspection Priority Ranking]
    F --> G[Human Review]
    G --> H[Field Inspection Feedback]
```

## 6. Expected Contributions

- Explainable inspection recommendations.
- Integration of AI Agents and statistical analysis.
- Traceable decision-making.
- Reproducible evaluation and continuous improvement.

## 7. Development Tools

- Overleaf
- LaTeX
- GitHub

## 8. Keywords

AI Agent, Water Management, DMA, Minimum Night Flow, Robust Statistics, Inspection Prioritization.

## 9. Project Status

Research Proposal - November 2026

The proposed methodology remains to be validated through experiments and field inspection feedback.

