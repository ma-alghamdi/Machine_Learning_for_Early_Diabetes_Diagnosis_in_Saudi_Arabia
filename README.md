# Machine Learning for Early Diabetes Diagnosis in Saudi Arabia

**A systematic review of ML based approaches, 2020 2024**

A collaborative academic project by Artificial Intelligence students at Imam Abdulrahman Bin Faisal University. It reviews how machine learning (ML) is used to diagnose and predict diabetes early in Saudi and wider Gulf/MENA populations, following the PRISMA methodology.

> **Read the full report:** [`report/Machine Learning for Early Diabetes Diagnosis in Saudi Arabia.pdf`](report/Machine%20Learning%20for%20Early%20Diabetes%20Diagnosis%20in%20Saudi%20Arabia.pdf) (19 pages)

---

## Why this review

Diabetes prevalence in Saudi Arabia is among the highest in the world, and early detection is key to preventing complications. Most high performing ML studies use Western or East Asian data, so it is unclear how well their models transfer to Saudi patients. This review asks what the evidence from Saudi and regional datasets actually shows.

## Research questions

1. How effectively do ML models diagnose or predict diabetes in clinical datasets that include Saudi or regional Gulf patients?
2. Which ML algorithms are used most, and how do their performance metrics compare?
3. Which clinical variables are consistently the strongest predictors?
4. How much do datasets from Saudi healthcare institutions affect diagnostic accuracy and generalisability?

## Method at a glance

| Step | Detail |
|---|---|
| Framework | PRISMA |
| Databases | Scopus, Google Scholar, IEEE Xplore |
| Search dates | 6 Oct 2024 and 8 Nov 2024 (three query versions logged) |
| Final query | ("Saudi population" OR "Saudi patients") AND ("Diabetes" OR "Type 1 Diabetes" OR "Type 2 Diabetes") AND ("Detection" OR "Prediction") AND ("Machine learning") |
| Inclusion | ML applied to diabetes diagnosis or prediction; Saudi or regional Middle Eastern patients in the data; reported metrics (AUC, accuracy, sensitivity, specificity); full text available |
| Exclusion | No full text; no ML; lifestyle, treatment or epidemiology only focus; no Saudi/Gulf representation; duplicates, abstracts only or non empirical reports |
| Appraisal | Criteria adapted from the Newcastle Ottawa Scale and AI specific frameworks: dataset quality, model transparency, validation, bias, metric reporting |

### Study selection (PRISMA)

![PRISMA flow diagram](figures/PRISMA%20Flow%20Diagram.png)

| Stage | Records |
|---|---|
| Identified (before deduplication) | 5,200 |
| After removing 500 duplicates | 4,700 |
| Excluded at title/abstract screening | 4,500 |
| Sought for full text retrieval | 200 (10 not retrieved) |
| Assessed for eligibility | 190 |
| **Included in the review** | **5** |

Full text exclusions were for paywalled access, irrelevance, or no Saudi population in the data.

## Included studies

| # | Study | Data source | Sample size | Models | Saudi involvement | Headline result |
|---|---|---|---|---|---|---|
| 1 | Almotiri et al., 2022, *IEEE Access* | KSU Medical City, Riyadh | 4,250 | RF, LR, SVM, GB | Primary Saudi dataset | RF accuracy 91.8% |
| 2 | Alghamdi et al., 2022, preprint | Ministry of Health clinics, Jeddah | 1,200 | SVM, KNN, DT, NB | Primary Saudi dataset | SVM accuracy 94% |
| 3 | Hassan et al., 2022, Elsevier | Multi country Middle East | 20,000+ | RF, XGBoost, LightGBM | Partial Saudi subset | Hybrid model AUC 0.94 |
| 4 | Rahman et al., 2024, *J. Healthcare Eng.* | UCI (training) + Gulf hospitals (validation) | 7,000 + ~1,500 | Ensemble, SVM, ANN | Saudi data in validation | AUC 0.96 |
| 5 | Elbashir et al., 2024, *PLOS ONE* | Seven MENA countries | 10,000 | DT, RF, XGBoost, NN | Includes Saudi hospitals | RF AUC 0.93 |

Two studies relied entirely on primary Saudi datasets; three used regional or multi country data. Metrics are as reported by each study and were not re computed or pooled.

## Key findings

- **Ensemble and hybrid models perform best.** Random Forest, XGBoost, SVM and stacking ensembles led across the included studies, with AUC up to 0.96.
- **The strongest predictors are metabolic.** Glucose, BMI, age, lipid profile, blood pressure and family history recur across datasets.
- **Regional data helps.** Models trained on Saudi or Gulf data showed greater clinical relevance.
- **Explainability is emerging but uneven.** Some studies use SHAP or similar tools; others remain "black boxes".

## Research gaps identified

- Few large, Saudi specific clinical datasets; many studies use single hospitals or regions
- Limited external or clinical validation
- Inconsistent metric reporting (e.g. PPV and NPV often missing), so models are hard to compare
- Narrow feature sets that leave out lifestyle, genetic and socioeconomic factors
- Class imbalance handled with SMOTE without checking that synthetic samples are realistic
- Little evaluation of real world deployment, privacy and workflow integration

## Repository structure

```
.
├── figures/
│   └── PRISMA Flow Diagram.png
├── included studies/
│   ├── A Proposed Technique Using Machine Learning for the Prediction of Diabetes Disease through a Mobile App.pdf
│   ├── A Comparison of Machine Learning Techniques for the Detection of Type 2 Diabetes Mellitus Experiences from Bangladesh.pdf
│   ├── A novel stacking ensemble for detecting three types of diabetes mellitus using a Saudi Arabian dataset Pre diabetes, T1DM, and T2DM.pdf
│   ├── Modeling the number of new cases of childhood type 1 diabetes using Poisson regression and machine learning methods a case study in Saudi Arabia.pdf
│   └── The Investigation of Employing Supervised Machine Learning Models to Predict Type 2 Diabetes Among Adults.pdf
├── report/
│   └── Machine Learning for Early Diabetes Diagnosis in Saudi Arabia.pdf
├── supplementary materials/
│   ├── Search Strategy Systematic Review.xlsx   # search log: dates, queries, per database counts
│   └── Data Extraction Framework.xlsx           # extraction table for the included studies
└── README.md
```

## Papers in the included studies folder

The PDFs kept in [`included studies/`](included%20studies/). Each file is named after the full title of the paper.

| # | Title | Venue | Year |
|---|---|---|---|
| 1 | A Proposed Technique Using Machine Learning for the Prediction of Diabetes Disease through a Mobile App | International Journal of Intelligent Systems | 2024 |
| 2 | A Comparison of Machine Learning Techniques for the Detection of Type 2 Diabetes Mellitus Experiences from Bangladesh | Information (MDPI) | 2023 |
| 3 | A novel stacking ensemble for detecting three types of diabetes mellitus using a Saudi Arabian dataset Pre diabetes, T1DM, and T2DM | Computers in Biology and Medicine | 2022 |
| 4 | Modeling the number of new cases of childhood type 1 diabetes using Poisson regression and machine learning methods a case study in Saudi Arabia | PLOS ONE | 2025 |
| 5 | The Investigation of Employing Supervised Machine Learning Models to Predict Type 2 Diabetes Among Adults | KSII Transactions on Internet and Information Systems | 2022 |

## Supplementary materials

- **Search strategy log:** records each search date, query and the number of results per database (Google Scholar, Scopus, IEEE Xplore).
- **Data extraction framework:** the template used to pull study, dataset, sample size, models, Saudi involvement and key findings from each included paper.

## Limitations

Only five studies met the criteria, and the review does not pool results statistically. Results from different studies use different datasets, preprocessing and metrics, so the figures above are indicative rather than directly comparable.

## Keywords

Diabetes Mellitus, Type 2 Diabetes, Machine Learning, Early Diagnosis, Predictive Accuracy, Saudi Arabia, PRISMA