# PCA on Breast Cancer Gene Expression Data (GSE5325)

Reproducing **Figure 1** of the [Nature Biotechnology Primer on PCA (2008)](https://www.nature.com/articles/nbt0308-303) using gene expression data from ER+ and ER− breast cancer patients.

---

## Background

Breast cancers are often classified by the expression of estrogen receptor (ER). ER+ tumours respond to hormone therapy; ER− ones do not. Two genes — **XBP1** and **GATA3** — are strongly co-expressed in ER+ samples and serve as a simple illustrative example of how PCA can separate biological classes.

The dataset is from the Gene Expression Omnibus: [GSE5325](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5325), containing expression profiles of **105 patient samples**.

---

## Repository Structure

```
PCA_Gene_Expression/
├── data/
│   ├── class.tsv          # Class labels: 1 = ER+, 0 = ER−
│   ├── filtered.tsv.gz    # Expression matrix (105 samples × 16,174 genes)
│   └── columns.tsv.gz     # Gene ID → gene symbol mapping
├── results/
│   ├── figure1a.png       # XBP1 vs GATA3 scatter plot
│   └── figure1c.png       # Projection of samples onto PC1
├── PCA_Gene_Expression.ipynb
└── README.md
```

---

## Goals

| Task | Output |
|------|--------|
| Extract XBP1 and GATA3 expression for all 105 patients and colour by ER status | `results/figure1a.png` |
| Run PCA on the 2-D (GATA3, XBP1) space and project onto PC1 | `results/figure1c.png` |

---

## How to Run

### Prerequisites

- Python ≥ 3.8
- Jupyter Notebook / VS Code with Jupyter extension
- Libraries: `numpy`, `pandas`, `matplotlib`, `scikit-learn`

Install dependencies:
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/PCA_Gene_Expression.git
cd PCA_Gene_Expression

# 2. Open the notebook
jupyter notebook PCA_Gene_Expression.ipynb
```

Then run all cells. Output plots will appear in the `results/` folder.

---

## Results

### Figure 1a — XBP1 vs GATA3 Scatter Plot

Each square is one patient. **Red** = ER+, **Black** = ER−.  
ER+ patients cluster in the upper-right, showing high co-expression of both genes.

![Figure 1a](results/figure1a.png)

---

### Figure 1c — Projection onto PC1

PC1 captures **~78% of the variance** in the 2-gene subspace and clearly separates ER+ from ER− patients along a single axis.

![Figure 1c](results/figure1c.png)

---

## Key Findings

- **PC1 explains 77.9% of variance** in the GATA3–XBP1 subspace.
- PC1 loadings are equal for both genes (−0.707 each), meaning PC1 essentially represents their average expression — a biologically interpretable signal.
- ER+ patients score significantly lower on PC1 (mean ≈ −1.0) vs ER− patients (mean ≈ +0.75), confirming that GATA3 and XBP1 co-expression is an ER+ marker.

---

## Reference

Ringnér, M. (2008). **What is principal component analysis?** *Nature Biotechnology*, 26(3), 303–304.  
https://doi.org/10.1038/nbt0308-303

---

## License

This project is for educational purposes. Expression data is publicly available via NCBI GEO (accession GSE5325).
