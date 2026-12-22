# Protein Multimodal Embeddings Benchmark: CLSS vs. S-PLM

An end-to-end comparative benchmark evaluating two contrastive multimodal Protein Language Models—**CLSS (32D)** and **S-PLM v1 (1280D)**—for **supervised structural classification** and **unsupervised latent space exploration** using sequence-only inputs on non-redundant **CATH-S40** protein domains.

---

## Overview & Motivation

Predicting structural relationships directly from amino acid sequences remains challenging in the *"twilight zone"* (≤ 40% sequence identity). Multimodal Protein Language Models address this by injecting 3D structural information during training via contrastive learning, enabling structure-aware inference from sequence alone.

This project compares two contrasting architectural paradigms:
- **S-PLM v1** (*Structure-aware Protein Language Model*): Frozen **ESM2-650M** backbone + 16 trainable adapter layers aligned with C<sub>α</sub> contact maps (Swin-Transformer) → **1,280D** dense embeddings.
- **CLSS** (*Contrastive Learning of Sequence and Structure*): Fine-tuned lightweight **ESM2-35M** sequence tower aligned with a frozen **ESM3** structure encoder → **32D** L2-normalized compact embeddings.

### Core Applications Built
1. **Supervised Structural Class Predictor:** Predicts CATH structural class (`Mainly Alpha`, `Mainly Beta`, `Alpha-Beta`) from raw FASTA sequences with calibrated class probabilities.
2. **Interactive Latent Space Explorer:** Visualizes and clusters protein representations using PCA, UMAP, K-Means, and Hierarchical (Ward) clustering with interactive Plotly metadata inspection.

---

## Dataset

Evaluations were conducted on **1,553 representative protein domains** from **CATH v4.3.0 (S40)** (≤ 40% sequence identity), ensuring models cannot rely on trivial sequence homology:

| CATH Class | Structural Description | Domains | Proportion |
| :---: | :--- | :---: | :---: |
| **3** | Alpha-Beta (α/β) | 795 | 51.19% |
| **1** | Mainly Alpha (α) | 498 | 32.07% |
| **2** | Mainly Beta (β) | 260 | 16.74% |

---

## Key Results

### 1. Supervised Classification: 5-Fold Stratified CV & Dimensionality Ablation

To ensure statistical robustness and test whether CLSS's advantage was merely due to lower dimensionality, we performed **5-Fold Stratified Cross-Validation** including a leak-free ablation study (**S-PLM + PCA 32D** fitted strictly inside each CV fold):

| Representation | Classifier | Accuracy (mean ± std) | F1-Macro (mean ± std) | MCC (mean ± std) |
| :--- | :--- | :---: | :---: | :---: |
| **CLSS (32D)** | **SVM (RBF)** | **0.9144 ± 0.0194** | **0.9036 ± 0.0200** | **0.8588 ± 0.0316** |
| **CLSS (32D)** | Logistic Regression | 0.8963 ± 0.0146 | 0.8849 ± 0.0162 | 0.8289 ± 0.0239 |
| **S-PLM (1280D)** | SVM (RBF) | 0.8867 ± 0.0105 | 0.8626 ± 0.0120 | 0.8120 ± 0.0177 |
| **S-PLM (1280D)** | Logistic Regression | 0.8725 ± 0.0124 | 0.8548 ± 0.0121 | 0.7907 ± 0.0217 |
| **CLSS (32D)** | Random Forest | 0.8680 ± 0.0206 | 0.8365 ± 0.0263 | 0.7824 ± 0.0344 |
| **S-PLM + PCA (32D)** *[Ablation]* | SVM (RBF) | 0.8629 ± 0.0079 | 0.8341 ± 0.0054 | 0.7717 ± 0.0133 |
| **S-PLM + PCA (32D)** *[Ablation]* | Logistic Regression | 0.8590 ± 0.0129 | 0.8320 ± 0.0161 | 0.7656 ± 0.0217 |
| **S-PLM (1280D)** | Random Forest | 0.8545 ± 0.0183 | 0.8185 ± 0.0265 | 0.7583 ± 0.0305 |
| **S-PLM + PCA (32D)** *[Ablation]* | Random Forest | 0.8390 ± 0.0201 | 0.7937 ± 0.0140 | 0.7334 ± 0.0359 |

> **Key Takeaway:** Despite using a ~20× smaller sequence backbone and **40× more compact vectors**, **CLSS + SVM** consistently outperformed S-PLM (reaching **92.93% Accuracy / 0.8842 MCC** on the 80/20 hold-out split). Compressing S-PLM to 32D via PCA degraded its MCC to **0.7717**, confirming that CLSS's superiority stems from higher nonlinear structural information density rather than lower dimensionality.

![Confusion Matrices](assets/confusion_matrices.png)

---

### 2. Unsupervised Clustering & Latent Space Geometry (Euclidean vs. Cosine)

Evaluating unsupervised clustering (*k* = 3) revealed a **performance inversion** compared to supervised classification, alongside the critical impact of matching preprocessing to contrastive geometry (**L2 normalization / cosine distance**):

| Embedding | Preprocessing (Metric) | Algorithm | Silhouette | ARI | NMI |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **S-PLM** | StandardScaler (Euclidean) | **K-Means** | 0.0639 | **0.2129** | **0.2824** |
| **S-PLM** | **L2 Normalization (Cosine)** | **K-Means** | **0.1304** | 0.2120 | 0.2775 |
| **CLSS** | StandardScaler (Euclidean) | K-Means | 0.0532 | 0.1581 | 0.2351 |
| **CLSS** | **L2 Normalization (Cosine)** | **K-Means** | **0.0947** | 0.1346 | 0.2062 |
| **CLSS** | StandardScaler (Euclidean) | Hierarchical (Ward) | 0.0387 | 0.1095 | 0.1633 |
| **CLSS** | L2 Normalization (Cosine) | Hierarchical (Ward) | 0.0272 | 0.1086 | 0.1764 |
| **S-PLM** | StandardScaler (Euclidean) | Hierarchical (Ward) | 0.0375 | 0.1037 | 0.1656 |
| **S-PLM** | L2 Normalization (Cosine) | Hierarchical (Ward) | 0.0843 | 0.0953 | 0.1687 |

> **Key Takeaways:**
> - **S-PLM + K-Means** achieved higher unsupervised alignment with CATH classes (ARI `0.2129`, NMI `0.2824`) and preserved more linear variance in 2D PCA (`19.5%` vs. `13.3%` for CLSS).
> - Switching from Euclidean scaling to **L2 Normalization (Cosine)** nearly **doubled the Silhouette Score** for K-Means in both models (`0.0639` → `0.1304` in S-PLM; `0.0532` → `0.0947` in CLSS), confirming the angular geometry of contrastive embeddings.
> - **K-Means** consistently outperformed **Hierarchical (Ward)** clustering because global iterative centroid updates avoid the irreversible propagation of early local merge errors.

![PCA vs UMAP Latent Spaces](assets/pca_vs_umap.png)

---

## Quick Usage Example

```python
# Predict the CATH structural class of a new protein sequence
sequence = "MNYNPEEQFRCTIIRGKAKNMLDNLLPAYANIIDDICPCDK..."
pred_label, probs = predecir_categoria(
    sequence,
    modelo="CLSS",
    clasificador="SVM",
    top_k=3
)

=== Prediction (CLSS + SVM) ===
Predicted category (cath_class): 3 (99.18%)

Top probabilities:
  - Class 3: 99.18%
  - Class 2: 0.68%
  - Class 1: 0.14%
