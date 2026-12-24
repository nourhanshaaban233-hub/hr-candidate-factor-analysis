# 🧩 What Do Interviewers Really Rate?

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="480" alt="Twelve scores mostly answer two questions. Can they do the job: experience 0.89, potential 0.82, academic record 0.78, job fit 0.67. Do we like meeting them: likeability 0.84, appearance 0.82, self-confidence 0.82, communication 0.70. 12 → 2 scores to hidden questions. 66% of the differences explained.">
</picture>
</p>

Job candidates were scored on 12 things, from experience to likeability. This project asks whether those are really 12 different judgements.

- **Problem:** Long scoring forms look detailed, but many scores rise and fall together.
- **Approach:** Used factor analysis, a method that finds the few hidden questions behind many scores, on 54 candidates.
- **Result:** The scores mostly answer two questions: *can they do the job?* and *do we like meeting them?* Together these explain 66% of the differences between candidates.

**[Open the notebook](notebooks/factor_analysis.ipynb)** · **[Get the data](data/FactorAnalysis.csv)** · [Run it yourself](#how-to-run)

*Python, factor_analyzer, pandas*

---

## Results in detail

Before the analysis, *Company Fit* was removed because it nearly repeats *Job Fit*, and *Organization* was combined with *Communication*. The remaining 10 scores fall into **two factors**:

<p align="center">
  <img src="assets/factor-loadings-heatmap.png" width="80%" alt="How strongly each score belongs to each of the two factors">
</p>

| Factor | High loadings | Interpretation |
|---|---|---|
| **Factor 1: Professional profile** | Experience, Potential, Academic record, Job Fit | Qualifications and track record |
| **Factor 2: Personal presence** | Likeability, Appearance, Self-confidence, Organization and Communication | Social skills and presentation |

*Job Fit* (0.67 and 0.42) and *Resume* (0.60 and 0.44) belong partly to **both** factors. Interviewers judge them partly on qualifications and partly on personality.

So when a panel rates a candidate, it is mostly answering two questions: *"Can they do the job?"* and *"Do we like meeting them?"* With only 54 candidates, this is a pattern to check on more data, not a rule.

<p align="center">
  <img src="assets/correlation-heatmap.png" width="55%" alt="Correlation heatmap of the 12 attributes">
  <img src="assets/scree-plot.png" width="40%" alt="Scree plot used to choose the number of factors">
</p>
<p align="center"><sub>Correlation matrix · scree plot used to choose the number of factors</sub></p>

## How it works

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

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/job-candidate-factor-analysis.git
cd job-candidate-factor-analysis
pip install -r requirements.txt
jupyter lab notebooks/factor_analysis.ipynb
```

The dataset is included in `data/FactorAnalysis.csv`.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221) · [More projects](https://github.com/nourhanshaaban233-hub)
