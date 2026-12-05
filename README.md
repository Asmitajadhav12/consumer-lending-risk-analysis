
# Consumer Lending Risk Analysis

An exploratory credit-risk analytics project examining repayment behaviour across consumer loan applications. The project combines data cleaning, exploratory data analysis (EDA), statistical hypothesis testing and logistic regression to identify the factors associated with loan default.

**Author:** Asmita Jadhav

---

## 1. Project Overview

The project analyses consumer lending application data to understand what separates applicants who repay their loans from those who default.

It focuses on two competing risks:

- **Credit Risk:** Approving applicants who may eventually default.
- **Opportunity Risk:** Rejecting applicants who would have successfully repaid their loans.

The objective is to identify meaningful risk indicators, understand borrower behaviour and translate analytical findings into practical credit policy recommendations.

## 2. Business Objectives

The analysis addresses the following questions:

1. How does external credit bureau score relate to loan default?
2. Does previous application refusal history provide useful risk information?
3. How do employment stability, occupation, age and region relate to default?
4. Does applicant income meaningfully distinguish defaulters from repayers?
5. Does the debt-service ratio provide a reliable indication of default risk?
6. Are applicants without previous credit history inherently riskier?
7. Which variables remain important when multiple factors are considered together?

## 3. Dataset Overview

The analysis uses three related datasets:

| Dataset | Records | Description |
|---|---:|---|
| Current Applications | 307,511 | Main loan application and repayment information |
| Previous Applications | 1,670,214 | Historical application behaviour |
| Data Dictionary | 160 | Variable descriptions and metadata |

After data cleaning and exclusions, the final analysis frame contains **307,335 applications and 104 columns**, including engineered features.

**Note:** Raw CSV datasets are not included in this public repository. They must be obtained separately from an authorised source and placed in the local `data/` directory.

## 4. Project Architecture

The analytical workflow follows this sequence:

```mermaid
flowchart TD
    A[Current Application Dataset] --> D[Data Cleaning]
    B[Previous Application Dataset] --> C[Historical Data Aggregation]
    C --> D
    E[Data Dictionary] --> D
    D --> F[Feature Engineering]
    F --> G[Exploratory Data Analysis]
    G --> H[Statistical Hypothesis Testing]
    H --> I[Effect Size Analysis]
    I --> J[Logistic Regression]
    J --> K[Risk Insights]
    K --> L[Credit Policy Recommendations]
```

## 5. Data Cleaning and Preparation

Major data preparation activities include:

- Handling missing values and identifying sentinel values.
- Recoding the `DAYS_EMPLOYED = 365243` system value as a missing employment record while retaining an indicator.
- Handling extreme income values using the 99.5th percentile cap for analysis.
- Removing 29 highly correlated numeric housing variables.
- Retaining meaningful categorical information and missing-value categories.
- Aggregating previous application history at applicant level.
- Excluding 172 applications without any external bureau score from the analysis frame.
- Removing four rows with an unidentifiable gender code (`XNA`).

The cleaning process focuses on preserving useful information rather than indiscriminately dropping incomplete records.

## 6. Exploratory Data Analysis

The EDA examines:

- Target variable distribution and portfolio default rate.
- Missing-value patterns.
- Univariate distributions of numerical variables.
- Categorical variables and default-rate differences.
- External bureau score distributions.
- Income and debt-service ratio behaviour.
- Age, occupation and employment patterns.
- Housing-related variables.
- Correlation between numerical features.
- Previous loan application behaviour.

Visualisations are available in the `outputs/visualizations/` directory.

## 7. Statistical Hypothesis Testing

Nine hypothesis tests were conducted at a significance level of 0.05.

The tests cover:

1. Income differences between defaulters and repayers.
2. Default-rate differences by gender.
3. Association between education and default.
4. Association between housing type and default.
5. Association between previous refusal history and default.
6. Comparison of portfolio default rate against a 7% benchmark.
7. Loan amount differences across occupations.
8. Differences in income variance.
9. External bureau score differences between defaulters and repayers.

Parametric tests were paired with distribution-free alternatives where applicable.

The analysis considers both statistical significance and effect size because large datasets can produce statistically significant results even when practical differences are small.

## 8. Key Findings

### 8.1 External Bureau Score

External bureau score is the strongest observed risk separator.

- Weakest score decile: 22.9% default rate.
- Strongest score decile: 2.0% default rate.
- Cohen's d: 0.84.

The default rate declines consistently across all ten score deciles.

### 8.2 Previous Refusal History

Previous application refusal behaviour provides a useful risk signal.

- Never refused: 7.1% default rate.
- Refused on more than two-thirds of previous applications: 16.1%.

This supports using refusal history as a manual-review trigger rather than an automatic rejection rule.

### 8.3 Income and Affordability

Income shows limited separation between defaulters and repayers.

- Lowest income quintile: 8.2% default rate.
- Highest income quintile: 6.5% default rate.
- Debt-service ratio bands: 7.2% to 8.8%.

The debt-service ratio does not show a clear monotonic relationship with default in the observed portfolio.

### 8.4 Thin Credit Files

Applicants without previous credit history show a 5.97% default rate, compared with 8.19% for applicants with recorded credit history.

This finding does not support automatically penalising applicants simply because they have no previous credit record.

### 8.5 Logistic Regression

A logistic regression baseline was developed using 13 standardised features.

| Metric | Result |
|---|---:|
| Applicants | 251,979 |
| Held-out ROC AUC | 0.727 |
| Five-fold CV AUC | 0.726 |
| Brier Score | 0.211 |

The external bureau score composite had the largest coefficient magnitude (-0.74), followed by employment tenure (-0.20).

The model is exploratory and requires additional validation before any production use.

## 9. Credit Policy Insights

The analysis supports the following considerations:

1. Use bureau score as a primary risk-segmentation signal.
2. Consider previous refusal history as an additional manual-review trigger.
3. Maintain affordability limits as borrower-protection safeguards.
4. Avoid automatically penalising applicants with no previous credit history.
5. Use appropriate income and employment verification based on the overall risk assessment.

These are analytical recommendations, not approved production lending rules. Proposed thresholds require independent validation and approval.

## 10. Repository Structure

```text
consumer-lending-risk-analysis/
│
├── data/
│   └── (Source datasets - not committed)
│
├── notebooks/
│   └── credit_risk_analysis.ipynb
│
├── outputs/
│   ├── README.txt
│   ├── results.json
│   └── visualizations/
│       ├── fig01_target_balance.png
│       ├── fig02_missing_values.png
│       ├── fig03_univariate.png
│       ├── fig04_boxplots_by_target.png
│       ├── fig05_categorical_default_rates.png
│       ├── fig06_ext_source_kde.png
│       ├── fig07_income_dti_default.png
│       ├── fig08_age_default.png
│       ├── fig09_employment_occupation_region.png
│       ├── fig10_housing_default.png
│       ├── fig11_affordability_grid.png
│       ├── fig12_age_occupation_heatmap.png
│       ├── fig13_housing_extsource.png
│       ├── fig14_correlation_matrix.png
│       ├── fig15_previous_loan_behaviour.png
│       ├── fig16_test_effect_sizes.png
│       ├── fig17_driver_ranking.png
│       ├── fig18_policy_matrix.png
│       └── fig19_roc_curve.png
│
├── presentation/
│   ├── Consumer_Lending_Risk_Insights_ppt.pptx
│   └── Credit_Policy_Strategy_.docx
│
├── .gitignore
└── README.md
```

## 11. Technologies Used

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy, Statsmodels
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

## 12. Running the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/Asmitajadhav12/consumer-lending-risk-analysis.git
```

### Step 2: Navigate to the project directory

```bash
cd consumer-lending-risk-analysis
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4: Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn jupyter
```

### Step 5: Add the datasets

Obtain the source datasets from an authorised source and place them in the expected local `data/` directory.

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`notebooks/credit_risk_analysis.ipynb`

Run the notebook cells in sequence.

## 13. Limitations

- The analysis is based on an observed portfolio and does not establish repayment outcomes for rejected applicants.
- The study is cross-sectional and does not include a complete loan-vintage analysis.
- Statistical associations do not establish causation.
- The 7% benchmark is an assumed comparison point.
- The logistic regression model is an exploratory baseline, not a production-ready credit-scoring system.
- Further out-of-time validation, calibration, fairness testing and monitoring are necessary.
- Any use of sensitive or protected attributes requires appropriate legal and compliance review.

## 14. Project Deliverables

- Exploratory Data Analysis notebook.
- Data cleaning and feature engineering.
- Nine statistical hypothesis tests.
- Logistic regression baseline.
- Visualisation outputs.
- Credit policy strategy document.
- Business presentation with key findings and recommendations.

---

## Author

**Asmita Jadhav**

Consumer Lending Risk Analysis | Data Analytics | Statistical Modelling
