# 🧩 What Really Drives Candidate Ratings? · Factor Analysis

HR researchers scored job candidates on **12 attributes**: academic record, appearance, experience, job fit, letter, likeability, potential, resume, self-confidence and more. Are there really 12 separate things being measured, or a few hidden factors behind them? This project uses **exploratory factor analysis** to find out.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![factor_analyzer](https://img.shields.io/badge/factor__analyzer-EFA-5A48C2)
![Statistics](https://img.shields.io/badge/Statistics-KMO%20%7C%20Bartlett-0A7D70)

<p align="center">
  <img src="assets/factor-loadings-heatmap.png" width="80%" alt="Factor loadings for each candidate attribute">
</p>

---

## Workflow

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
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
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A,H c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class B,I c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class C c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class D c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class E c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class F c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class G c6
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
  <img src="assets/correlation-heatmap.png" width="55%" alt="Correlation heatmap of the 12 attributes">
  <img src="assets/scree-plot.png" width="40%" alt="Scree plot used to choose the number of factors">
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
