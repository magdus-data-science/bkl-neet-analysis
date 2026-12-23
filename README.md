# bkl-neet-analysis
Data analysis of factors associated with NEET status using BKL survey data. The project includes data cleaning, exploratory data analysis, statistical analysis, logistic regression, machine learning models, and Power BI visualizations.
Analysis of Factors Associated with NEET Status – BKL

## About the Project

This project presents a comprehensive analysis of data from the Human Capital Balance (BKL – *Bilans Kapitału Ludzkiego*) study, aimed at identifying factors associated with NEET status.

NEET (*Not in Employment, Education or Training*) refers to individuals who are not employed, not enrolled in education, and not participating in any form of training.

The analysis incorporates Exploratory Data Analysis (EDA), statistical methods, and machine learning. This project was developed as part of a data analyst’s portfolio.

## Project Objectives

- Identifying demographic, educational, and territorial characteristics associated with NEET status.
- Analyzing differences between individuals with and without NEET status.
- Evaluating statistical relationships between selected variables.
- Applying logistic regression to analyze the odds of having NEET status.
- Building and comparing classification models.
- Identifying the most significant features used by predictive models.
- Creating an interactive dashboard in Power BI.

## Data Source

The data originates from the Human Capital Balance (BKL) study, covering the years 2021–2022.

The original dataset consisted of:
- 2,529 observations,
- 910 variables.

For the purposes of this project, a data audit was conducted, followed by variable selection and the preparation of a target variable.

### Target Variable

`neet_target`:
- `1` – individual with NEET status,
- `0` – individual without NEET status. In the analyzed sample:
- 753 NEET individuals (29.8%),
- 1,776 non-NEET individuals (70.2%).

## Tools and technologies used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- Power BI
- Git and GitHub

## Project structure

```text
BKL-NEET-Analysis/
│
├── data/
│
├── notebooks/
│   ├── 01_converting.ipynb   # Conversion from .sav file
|   ├── 02_data.cleaning.ipynb # 
│   ├── 03_eda.ipynb          # Exploratory Data Analysis (EDA)
│   ├── 04_statistics.ipynb  # Statistical analysis                         
│   └── 05_ml.ipynb     # Machine Learning modeling
│
├── reports/              
│   └── neet_report.pdf            # Final report
│
├── figures/           # Charts and visualizations
│
├── dashboard/
│   └── dashboard.pbix        # Power BI dashboard
│
├── requirements.txt
└── README.md
```

## Methodology

1. Data cleaning and preprocessing
2. Feature engineering
3. Exploratory Data Analysis
4. Statistical analysis
5. Machine learning modeling
6. Dashboard development  

## Machine Learning

Three classification algorithms were compared:
- Dummy Classifier,
- Logistic Regression,
- Random Forest.

The following techniques were employed:
- 80:20 train-test split,
- stratification,
- data processing pipeline,
- imputation of missing values,
- One-Hot Encoding,
- scaling of numerical variables,
- five-fold cross-validation.

Models were evaluated using:
- Accuracy,
- Balanced Accuracy,
- Precision,
- Recall,
- F1-score,
- ROC-AUC,
- Average Precision.

Additionally, a confusion matrix analysis and an assessment of Permutation Importance were performed. ### 5. Power BI Dashboard

The results of the analysis were used to develop an interactive dashboard that presents:
- the structure of the NEET population,
- demographic differences,
- educational correlations,
- the results of statistical analysis,
- the outcomes of predictive modeling.

## Key Findings

Logistic regression analysis revealed significant associations between NEET status and age, gender, and level of education.

Key findings:
- a one-year increase in age was associated with an approximately 7.7% increase in the odds of having NEET status,
- men had lower odds of being in the NEET category compared to women,
- a higher level of education was associated with lower odds of belonging to the NEET group.

The Random Forest model achieved the best predictive performance on the test dataset:

| Metric | Score |
|---|---:|
| Accuracy | 0.820 |
| Balanced Accuracy | 0.798 |
| Precision | 0.683 |
| Recall | 0.742 |
| F1-score | 0.711 |
| ROC-AUC | 0.881 |
| Average Precision | 0.770 |

In the Random Forest model, age and participation in further education/training were the most significant predictive factors.

## Limitations of the Analysis

- Descriptive analyses and chi-square tests present unweighted results.
- Logistic regression incorporates population weights; however, the method used does not fully account for the complex survey design.
- Machine learning models did not utilize population weights.
- Predictive results pertain specifically to the sample analyzed.
- Variables related to education and professional training require careful handling to prevent data leakage.
- The analysis is observational in nature, precluding causal inferences.

## Conclusions

This project demonstrates how to integrate exploratory data analysis, statistical methods, and machine learning to investigate a social issue.

The findings highlight the significance of age, gender, and educational attainment in analyzing NEET status. Among the algorithms evaluated, the Random Forest model yielded the best classification performance.

The project serves as a practical application of data analysis methods to the study of social phenomena.

## Author

Portfolio project – Data Analyst.

## License and Data Usage

The source data originates from the BKL (Human Capital Balance) survey. Before making any datasets publicly available, it is essential to verify the applicable license terms and data-sharing policies. The repository should contain only code and materials permitted for public release.
