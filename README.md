# Length-Matched Four-Group Evaluation of Sequence Complexity and Annotation Status in DeepGOWeb Protein Function Prediction

**DOI(Latest Version):**  https://doi.org/10.5281/zenodo.23301043  
**DOI(v1.0.0 snapshot):** https://doi.org/10.5281/zenodo.24970353  
**Author:** Darshan Jagtap  
**Domain:** Computational Biology / Bioinformatics Benchmarking  
**Platform:** Python 3 (Google Colab / Linux Container)  
**Primary Reproducibility Assets:** `analysis_pipeline.ipynb`, `results/deepgo_predictions_master.csv`, `results/cohort_summary_stats.csv`, `results/statistical_tests.csv`, `results/figures/definitive_manuscript_dashboard.png`  

---

## 1. Project Overview & Objective
Sequence-based deep learning models are widely used to infer Gene Ontology (GO) annotations from primary amino acid sequences. However, sequence composition—particularly low-complexity regions (LCRs), homopolymeric repeats, and absence of prior database annotations—can influence functional prediction volume and confidence profiles.

This study evaluates **DeepGOPlus** (queried live via the official **DeepGOWeb REST API**) across a **length-matched, mutually exclusive 400-sequence benchmark (`n = 100` per cohort)** drawn from reviewed human (*Homo sapiens*, TaxID `9606`) UniProtKB/Swiss-Prot entries and matched synthetic controls. All raw UniProt and DeepGOWeb JSON payloads are archived alongside the master dataset for full auditability.

---

## 2. Cohort Definitions & Length-Matching Protocol
To eliminate sequence length as a confounding variable, all sequences were restricted to **200–1,000 amino acids** containing only standard canonical residues (`ACDEFGHIKLMNPQRSTVWY`). Cohorts were constructed without accession or sequence overlap (`400` unique sequences; `SEED = 42`):

1. **`Biological_Normal` (`n = 100`):** Reviewed human proteins with ≥ 1 UniProt GO cross-reference and minimum 20-residue sliding-window Shannon entropy > 2.5 bits.
2. **`Biological_LCR_Rich` (`n = 100`):** Reviewed human proteins with ≥ 1 UniProt GO cross-reference and minimum 20-residue sliding-window Shannon entropy ≤ 2.5 bits, greedy length-matched to `Biological_Normal`.
3. **`Biological_Unannotated` (`n = 100`):** Reviewed human proteins with `0` curated GO cross-references in the `uniProtKBCrossReferences` schema, greedy length-matched to `Biological_Normal`.
4. **`Synthetic_Homopolymer` (`n = 100`):** Pure single-amino-acid homopolymer controls (`0.0` bits entropy, `0` biological GO terms) generated at exact 1:1 matched lengths to `Biological_Normal`.

---

## 3. Empirical Summary Matrix (`n = 400`)

| Cohort | N | Length (Mean ± SD) | Min Entropy (Mean ± SD) | True UniProt GO (Mean ± SD) | Predicted GO Count (Mean ± SD / Median [IQR]) | Mean Confidence (Mean ± SD) | Max Confidence (Mean ± SD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Biological_Normal` | 100 | 528.6 ± 218.1 | 2.7105 ± 0.1221 | 16.67 ± 14.28 | 46.07 ± 30.25 / 39.0 [34.2] | 0.4849 ± 0.0624 | 0.8322 ± 0.0782 |
| `Biological_LCR_Rich` | 100 | 530.8 ± 212.7 | 2.0360 ± 0.4712 | 18.13 ± 15.01 | 44.26 ± 24.79 / 38.0 [33.5] | 0.4965 ± 0.0581 | 0.8440 ± 0.0660 |
| `Biological_Unannotated` | 100 | 522.8 ± 210.4 | 2.3513 ± 0.4494 | 0.00 ± 0.00 | 18.32 ± 23.66 / 9.0 [22.2] | 0.4312 ± 0.1334 | 0.6051 ± 0.2590 |
| `Synthetic_Homopolymer` | 100 | 528.6 ± 218.1 | 0.0000 ± 0.0000 | 0.00 ± 0.00 | 66.30 ± 44.74 / 54.5 [60.0] | 0.3266 ± 0.1115 | 0.3998 ± 0.1346 |

### Operational Metric Definitions:
* **True UniProt GO:** Count of unique Gene Ontology (`GO`) cross-references present in each entry's UniProtKB `uniProtKBCrossReferences` JSON array.
* **Predicted GO Count:** Total number of GO terms returned by DeepGOWeb with confidence score ≥ 0.30 across Biological Process (BP), Molecular Function (MF), and Cellular Component (CC) ontologies.
* **Mean / Max Confidence:** Arithmetic mean and maximum confidence score across all predicted GO terms (≥ 0.30) for a given sequence; sequences receiving `0` predictions above threshold are assigned `0.0` so zero-output behavior is explicitly captured.

---

## 4. Non-Parametric Statistical Comparisons (vs. `Biological_Normal`)
Two-sided Mann-Whitney U tests were performed against `Biological_Normal` (`n = 100` per group) with Bonferroni correction across 15 tests (\(\alpha_{\text{adj}} = 0.05 / 15 = 0.0033\)):

| Comparison vs. `Biological_Normal` | Metric | Mann-Whitney U | Raw P-Value | Bonferroni P-Value | Rank-Biserial r |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `Biological_LCR_Rich` | `Length` | 4959.5 | 0.9221 | 1.0000 | 0.0081 |
| `Biological_LCR_Rich` | `Min_Entropy` | 10000.0 | 2.54e-34 | 3.80e-33 | -1.0000 |
| `Biological_LCR_Rich` | `Predicted_GO_Count` | 5042.5 | 0.9182 | 1.0000 | -0.0085 |
| `Biological_LCR_Rich` | `Mean_DeepGO_Confidence` | 4178.0 | 0.0447 | 0.6709 | 0.1644 |
| `Biological_LCR_Rich` | `Max_DeepGO_Confidence` | 4757.0 | 0.5535 | 1.0000 | 0.0486 |
| `Biological_Unannotated` | `Length` | 5055.5 | 0.8931 | 1.0000 | -0.0111 |
| `Biological_Unannotated` | `Min_Entropy` | 8008.0 | 1.99e-13 | 2.99e-12 | -0.6016 |
| `Biological_Unannotated` | `Predicted_GO_Count` | 8255.5 | 1.75e-15 | 2.62e-14 | -0.6511 |
| `Biological_Unannotated` | `Mean_DeepGO_Confidence` | 7064.0 | 4.61e-07 | 6.91e-06 | -0.4128 |
| `Biological_Unannotated` | `Max_DeepGO_Confidence` | 7108.0 | 2.61e-07 | 3.92e-06 | -0.4216 |
| `Synthetic_Homopolymer` | `Length` | 5000.0 | 1.0000 | 1.0000 | 0.0000 |
| `Synthetic_Homopolymer` | `Min_Entropy` | 10000.0 | 5.58e-39 | 8.37e-38 | -1.0000 |
| `Synthetic_Homopolymer` | `Predicted_GO_Count` | 3580.0 | 5.16e-04 | 0.0077 | 0.2840 |
| `Synthetic_Homopolymer` | `Mean_DeepGO_Confidence` | 10000.0 | 2.33e-34 | 3.50e-33 | -1.0000 |
| `Synthetic_Homopolymer` | `Max_DeepGO_Confidence` | 10000.0 | 2.33e-34 | 3.50e-33 | -1.0000 |

### Key Empirical Findings:
1. **Effective Length Control:** Cohort lengths show no statistically significant difference from `Biological_Normal` (p > 0.89 across all comparisons), confirming that length confounding was successfully removed.
2. **Homopolymer Prediction Flooding at Low Confidence:** **90.0% (`90/100`)** of pure `Synthetic_Homopolymer` sequences received at least one functional GO prediction (≥ 0.30), and **80.0% (`80/100`)** received ≥ 20 predicted GO terms. Synthetic homopolymers yielded significantly higher prediction counts than `Biological_Normal` (median `54.5` vs. `39.0`, Bonferroni p = 0.0077), concentrated in low-confidence predictions just above the `0.30` cutoff (mean confidence `0.3266` vs. `0.4849`, Bonferroni p = 3.50 × 10⁻³³).
3. **Natural Biological LCRs vs. Synthetic Repeats:** Naturally occurring `Biological_LCR_Rich` proteins did not exhibit inflated prediction counts or confidence scores relative to `Biological_Normal` (median `38.0` vs. `39.0`, Bonferroni p = 1.0000), demonstrating that localized low-complexity regions embedded within real human proteins behave differently from extreme homopolymeric repeats.
4. **Conservative Behavior on Unannotated Human Proteins:** `Biological_Unannotated` human proteins received substantially fewer predictions (median `9.0` vs. `39.0`, Bonferroni p = 2.62 × 10⁻¹⁴) and lower confidence scores than annotated controls.

---

## 5. Methodological Limitations
1. **Single External Predictor:** Findings reflect DeepGOPlus via DeepGOWeb at a fixed `0.30` threshold and may not generalize to structure-aware or protein-language-model predictors without separate evaluation.
2. **LCR Detection Heuristic:** Low-complexity regions were identified using a 20-residue sliding-window Shannon entropy cutoff (≤ 2.5 bits) rather than dedicated LCR segmentation algorithms such as `SEG` or `fLPS2`.
3. **Unannotated Cohort Definition:** `Biological_Unannotated` reflects reviewed UniProtKB entries lacking `GO` cross-references in the retrieved API payload and may include proteins with functional evidence documented in free-text fields or non-GO databases.
4. **Observational Scope:** Results describe empirical associations observed in this 400-sequence benchmark and do not establish causal mechanisms inside the neural network architecture.

---

## 6. Repository Structure
```text
BioAI-Protein-Complexity/
├── README.md                                        # Study documentation, tables, and statistical findings
├── analysis_pipeline.ipynb                          # Clean, self-contained 6-cell Colab execution notebook
├── inputs/
│   ├── uniprot_pool.csv                             # Filtered human UniProt sequence pool
│   └── study_cohorts_400.csv                        # Length-matched 400-sequence cohort assignment table
├── raw_uniprot/                                     # Archived raw UniProtKB JSON response pages
├── raw_deepgo/                                      # Archived raw DeepGOWeb JSON prediction responses (400 files)
└── results/
    ├── deepgo_predictions_master.csv                # Complete 400-row master evaluation dataset
    ├── cohort_summary_stats.csv                     # Cohort-level summary statistics (Mean, SD, Median, IQR)
    ├── statistical_tests.csv                        # Mann-Whitney U and Bonferroni-corrected p-values
    └── figures/
        └── definitive_manuscript_dashboard.png      # 4-panel comparative diagnostic figure (300 DPI)
```
