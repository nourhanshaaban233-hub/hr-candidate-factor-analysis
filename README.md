# 🧩 What Really Drives Candidate Ratings? · Factor Analysis

HR researchers scored job candidates on **12 attributes**: academic record, appearance, experience, job fit, letter, likeability, potential, resume, self-confidence and more. Are there really 12 separate things being measured, or a few hidden factors behind them? This project uses **exploratory factor analysis** to find out.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![factor_analyzer](https://img.shields.io/badge/factor__analyzer-EFA-5A48C2)
![Statistics](https://img.shields.io/badge/Statistics-KMO%20%7C%20Bartlett-0A7D70)

<p align="center">
  <img src="assets/factor_analysis_c088.png" width="80%" alt="Factor loadings for each candidate attribute">
</p>

---

## Workflow

```mermaid
flowchart LR
    A[Candidate ratings<br/>12 variables] --> B[Inspect & clean<br/>missing values, duplicates,<br/>IQR outliers]
    B --> C[EDA<br/>correlation heatmap,<br/>histograms, scatter plots]
    C --> D[Pre-processing<br/>linearity check,<br/>standardisation, log transform]
    D --> E{Is the data<br/>factorable?}
    E -->|KMO = 0.76| F[Adequate]
    E -->|Bartlett's test| F
    F --> G[Scree plot<br/>of eigenvalues]
    G --> H[Factor analysis<br/>with optimal factors]
    H --> I[Loadings →<br/>interpret factors]
```

## Findings

The 12 ratings collapse into **two underlying factors**:

| Factor | High loadings | Interpretation |
|---|---|---|
| **Factor 1: Professional profile** | Experience, Potential, Academic record | Qualifications and track record. A predictor of job performance. |
| **Factor 2: Personal presence** | Appearance, Likeability, (Self-confidence) | Social skills and presentation. A predictor of team and culture fit. |

*Job Fit* and *Self-Confidence* load on **both** factors. Interviewers judge them partly on qualifications and partly on personality.

So when a panel rates a candidate, it is mostly answering two questions: *"Can they do the job?"* and *"Will we enjoy working with them?"*

<p align="center">
  <img src="assets/factor_analysis_c043.png" width="55%" alt="Correlation heatmap of the 12 attributes">
  <img src="assets/factor_analysis_c082.png" width="40%" alt="Scree plot used to choose the number of factors">
</p>
<p align="center"><sub>Correlation matrix · scree plot used to choose the number of factors</sub></p>

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/job-candidate-factor-analysis.git
cd job-candidate-factor-analysis
pip install -r requirements.txt
jupyter lab notebooks/factor_analysis.ipynb
```

The dataset is included in `data/FactorAnalysis.csv`.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
