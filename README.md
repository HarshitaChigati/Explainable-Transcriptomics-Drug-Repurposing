# Explainable Drug Repurposing Pipeline
### A Transcriptomics-Guided Pathway-Centric Framework for Explainable Therapeutic Prioritization

---

## Overview

Drug repurposing provides a faster and more cost-effective alternative to traditional drug discovery by identifying new therapeutic applications for existing compounds. Most transcriptomics-driven repurposing approaches directly associate differentially expressed genes (DEGs) with known drug targets, often treating genes as independent biological units.

This project presents an **end-to-end explainable drug repurposing pipeline** that instead adopts a **pathway-centric strategy**. Differential gene expression is integrated with functional enrichment analysis and curated drug–target knowledge to prioritize therapeutics based on the disease mechanisms they perturb rather than simply the number of genes they target.

The framework introduces a transparent Pathway Perturbation Score (PPS) that integrates transcriptomic disease evidence with drug target coverage, allowing every ranked drug to be traced back to the biological pathways contributing to its prioritization.

The complete workflow is demonstrated using **Idiopathic Pulmonary Fibrosis (IPF)** as a case study but is designed to be adaptable to other diseases by replacing the input transcriptomic dataset.

---

## Contributions

This project introduces:

- A pathway-centric transcriptomics framework for drug repurposing.
- A novel Pathway Perturbation Score (PPS) integrating transcriptomic disease evidence with drug target coverage.
- Independent Reactome and KEGG therapeutic prioritization.
- Consensus ranking using standardized pathway-specific scores.
- Fully explainable therapeutic predictions through pathway-level contribution analysis.
- A modular workflow that can be adapted to other transcriptomic diseases.

---

# Figure 1. Explainable Drug Repurposing Framework

```mermaid
flowchart TD

A[Transcriptomic Dataset] --> B[Differential Expression Analysis]
B --> C[Differentially Expressed Genes]
C --> D[Functional Enrichment]

D --> E1[Reactome]
D --> E2[KEGG]

E1 --> F1[Pathway Scores]
E2 --> F2[Pathway Scores]

F1 --> G[Pathway-Gene Mapping]
F2 --> G

G --> H[Drug-Target Mapping<br>ChEMBL]

H --> I[Target Coverage]

F1 --> J[Reactome PPS]
I --> J

F2 --> K[KEGG PPS]
I --> K

J --> L[Consensus Z-score]
K --> L

L --> M[Explainable Drug Ranking]
```

---

## Motivation

Conventional transcriptomics-based drug repurposing pipelines typically follow a gene-centric workflow:

```text
Differentially Expressed Genes
            ↓
     Drug Target Mapping
            ↓
     Candidate Drugs
```

While effective, this assumes that every differentially expressed gene contributes equally to disease biology.

This project instead treats **biological pathways as the primary functional units of disease**.

```text
Transcriptomic Dataset
            ↓
Differential Expression Analysis
            ↓
Functional Enrichment
            ↓
Disease Evidence
            ↓
Pathway–Gene Mapping
            ↓
Drug–Target Mapping
            ↓
Target Coverage
            ↓
Pathway Perturbation Score (PPS)
            ↓
Explainable Drug Ranking
```

Every prediction therefore has a complete chain of biological evidence from transcriptomic alterations to pathway-level mechanisms and drug–target interactions.

---

# Pipeline Overview

The workflow consists of the following modules:

1. Transcriptomic data preprocessing
2. Differential gene expression analysis
3. Gene annotation
4. Functional enrichment analysis
5. Disease evidence generation
6. Pathway–gene mapping
7. Drug–target mapping
8. Drug annotation
9. Pathway Perturbation Score (Reactome)
10. Pathway Perturbation Score (KEGG)
11. Consensus ranking
12. Explainability report generation

---

# Results at a Glance

The framework was evaluated using the publicly available **GSE213001** bulk RNA-seq dataset for **Idiopathic Pulmonary Fibrosis (IPF)**.

| Metric | Value |
|---------|------:|
| Genes analyzed | **15,065** |
| Samples analyzed | **103** (62 IPF, 41 Healthy Controls) |
| Differentially expressed genes | **1,855** |
| Significant Reactome pathways | **41** |
| Significant KEGG pathways | **23** |
| Disease-associated pathway genes | **306** |
| Druggable genes (ChEMBL) | **130** |
| Genes without curated mechanistic targets | **176** |
| Curated drug–target interactions | **683** |
| Candidate drugs prioritized | **604** |

These results demonstrate the progression from transcriptomic disease signatures to biologically interpretable therapeutic prioritization through the proposed pathway-centric framework.

---

# Methodology

| Stage | Input | Output |
|------|------|------|
| Transcriptomic Analysis | RNA-seq expression matrix | Differentially expressed genes |
| Gene Annotation | Ensembl IDs | Gene symbols, UniProt IDs |
| Functional Enrichment | DEGs | GO, Reactome and KEGG pathways |
| Disease Evidence | Enriched pathways | Pathway Scores |
| Pathway–Gene Mapping | Significant pathways | Disease pathway network |
| Drug–Target Mapping | Disease genes | Curated drug targets |
| Drug Annotation | ChEMBL | Drug metadata |
| Target Coverage | Drug–pathway pairs | Fraction of disease genes targeted |
| Pathway Perturbation Score | Pathway Score × Target Coverage | Reactome PPS / KEGG PPS |
| Consensus Ranking | Reactome PPS + KEGG PPS | Consensus Z-score |
| Explainability Report | Ranked drugs | Pathway-level evidence profile |

---

# Experimental Results: Idiopathic Pulmonary Fibrosis (IPF)

The framework was evaluated using the public GEO RNA-seq dataset **GSE213001**.

## Dataset

| Metric | Value |
|------|------:|
| Total genes | 15,065 |
| Total samples | 139 |
| IPF samples | 62 |
| Healthy controls | 41 |
| Samples analyzed | 103 |

---

## Differential Expression

| Metric | Value |
|------|------:|
| Differentially expressed genes | 1,855 |

Differential expression was performed using **Welch's t-test**, followed by **Benjamini–Hochberg false discovery rate correction**.

---

## Functional Enrichment

| Database | Significant Pathways |
|------|------:|
| Reactome | 41 |
| KEGG | 23 |

---

## Disease Pathway Network

| Metric | Value |
|------|------:|
| Disease-associated pathway genes | 306 |

---

## Drug Mapping

| Metric | Value |
|------|------:|
| Druggable genes | 130 |
| Genes without curated targets | 176 |
| Curated drug–target interactions | 683 |
| Candidate drugs | 604 |

Genes lacking curated mechanism-of-action targets were retained throughout the biological analysis but excluded from therapeutic prioritization because no curated pharmacological evidence currently exists for those genes within ChEMBL.

---

# Pathway Perturbation Score (PPS)

The **Pathway Perturbation Score (PPS)** is the central methodological contribution of this project.

Unlike conventional transcriptomics-driven drug repurposing methods that score genes or drugs directly, PPS quantifies how strongly a drug perturbs transcriptomically supported disease pathways, providing an interpretable bridge between disease biology and pharmacology.

PPS adopts a **pathway-centric strategy**, recognizing that disease phenotypes are driven by coordinated perturbations of biological mechanisms rather than isolated genes. Instead of asking *"How many disease genes does a drug target?"*, PPS asks:

> **How effectively does a drug perturb transcriptomically supported disease mechanisms?**

To answer this, PPS integrates two independent sources of evidence:

- **Disease Evidence** – pathway-level evidence derived from transcriptomic enrichment analysis and represented by the `Pathway_Score`.
- **Target Coverage** – the proportion of disease-associated genes within each pathway that are targeted by a drug.

For every drug–pathway pair, a **pathway contribution** is calculated as:

```text
Contribution = Pathway_Score × Target_Coverage
```

where

```text
Target_Coverage =
(Number of disease-associated genes targeted by the drug)
/
(Total number of disease-associated genes within that pathway)
```

The overall **Pathway Perturbation Score** is then computed by summing the contributions from all enriched pathways associated with the drug:

```text
PPS = Σ (Pathway_Score × Target_Coverage)
```

Within this framework:

- `Pathway_Score` represents the transcriptomic disease evidence propagated from the functional enrichment analysis.
- `Target_Coverage` quantifies the extent to which a drug perturbs each disease-associated pathway.
- **PPS** integrates these two evidence streams into a single biologically interpretable score.

To preserve the independence of pathway resources, **Reactome PPS** and **KEGG PPS** are computed separately rather than combined directly. This avoids assuming that pathway definitions across databases are equivalent or independent.

For cross-database comparison, PPS values are standardized independently within Reactome and KEGG using **Z-score normalization**. The standardized scores are then combined to generate an optional **Consensus Z-score**, providing a unified ranking while preserving the underlying database-specific evidence.

Unlike conventional drug-ranking approaches, PPS is inherently **explainable**. Every drug score can be decomposed into individual pathway contributions, allowing each prediction to be traced back through:

```text
Drug
    ↓
Targeted Genes
    ↓
Disease-associated Pathways
    ↓
Pathway Contribution
    ↓
Overall PPS
```

This transparent chain of evidence enables every prioritized therapeutic candidate to be interpreted in terms of the transcriptomic disease mechanisms supporting its ranking, making the framework both biologically meaningful and readily auditable.

---

# Explainability

Unlike conventional ranking methods, every prediction produced by PPS is fully explainable.

For each prioritized drug the framework reports:

- contributing pathways
- disease evidence (Pathway Score)
- target coverage
- pathway contribution
- overall Reactome PPS
- overall KEGG PPS
- Consensus Z-score

This allows every prediction to be traced back to transcriptomic disease mechanisms.

---

# Biological Interpretation

The IPF case study demonstrated that the highest-ranking compounds predominantly targeted extracellular matrix remodeling, collagen organization, and matrix metalloproteinase pathways, consistent with established mechanisms underlying pulmonary fibrosis.

The approved IPF therapies **Nintedanib** and **Pirfenidone** were not recovered because their mechanisms are incompletely represented within the current ChEMBL mechanism-of-action annotations used in this study. Their absence therefore reflects limitations of the available pharmacological knowledge base rather than limitations of the scoring framework itself.

---

# Key Features

- End-to-end transcriptomics-driven drug repurposing pipeline
- Differential expression using Welch's t-test and Benjamini–Hochberg FDR
- Functional enrichment using GO, Reactome and KEGG
- Pathway-centric therapeutic prioritization
- Explainable Pathway Perturbation Score (PPS)
- Independent Reactome and KEGG scoring
- Consensus Z-score ranking
- Pathway-level explainability for every predicted drug
- Modular design adaptable to other diseases

---

# Technologies

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- mygene
- g:Profiler
- Gene Ontology
- Reactome
- KEGG
- UniProt
- ChEMBL

---

# Repository Structure

```text
Explainable-Drug-Repurposing-Pipeline/

├── README.md
├── Explainable_Drug_Repurposing_Pipeline.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── data/
    └── README.md
```

---

# Current Limitations

- Disease evidence is derived from transcriptomic data alone and does not incorporate proteomics or other omics layers.
- Reactome and KEGG contain partially overlapping biological pathways. Version 1 intentionally preserves this redundancy to retain biological context and avoid introducing subjective pathway merging strategies.
- Drug–target knowledge is limited by currently curated ChEMBL mechanism annotations.
- Pathway Scores represent disease evidence derived from enrichment analysis rather than absolute biological importance.
- Although pathway redundancy may lead to multiple related pathways contributing to a drug's overall PPS, this behavior was intentionally retained in Version 1 to preserve biological interpretability and avoid introducing subjective pathway grouping.

---

# Future Work

Future versions of this framework will incorporate:

- Protein–protein interaction networks (STRING/BioGRID)
- Network propagation algorithms
- Multi-omics integration
- Single-cell transcriptomics
- Machine learning–based pathway weighting
- Automated disease-specific web application
- Interactive explainability dashboard

---

## Project Status

This repository represents Version 1 of the Explainable Drug Repurposing Pipeline. Future releases will extend the framework through network-based analyses, pathway redundancy modeling, multi-omics integration, and an interactive web application for disease-agnostic therapeutic prioritization.

---

# Acknowledgements

This project makes use of publicly available biological resources including GEO, g:Profiler, Gene Ontology, Reactome, KEGG, UniProt, mygene, and ChEMBL. Their openly accessible databases and tools made this work possible.