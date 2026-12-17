# Credit Risk Prediction in Python: company default modelling with Logistic Regression, Random Forest and LDA

**A financial risk analytics project that predicts which of 3,478 companies will default, using 67 balance-sheet, growth, liquidity and cash-flow variables. A logistic regression (about 83% accuracy at a 0.17 cut-off) explains the drivers best: debt, net working capital, market cap and asset growth. A second part analyses market risk from stock prices.**

---

## What this project does

**Part 1: default prediction** (`FRA_Mil_1_Deepti.ipynb`, `FRA_Mil_1 and 2_Deepti.ipynb`)
- Data: `Company_Data2015-1.xlsx`, 3,478 companies × 67 variables. `Data_Dictionary.xlsx` explains each one.
- The target `default` is 1 when next year's net worth is not positive. About 11% of companies default.
- Outlier treatment, missing values, univariate and bivariate analysis, correlation.
- Models: Logistic Regression (statsmodels, variables picked with VIF and p-values, tuned cut-off), Random Forest (GridSearchCV) and LDA.

**Part 2: market risk** (`FRA Mil-2 part 2_Deepti.ipynb`)
- Data: `Market+Risk+Dataset.csv`, weekly prices of 10 Indian stocks from 2014 (Infosys, Indian Hotels, Mahindra & Mahindra, Axis Bank, SAIL, Shree Cement, Sun Pharma, Jindal Steel, Idea Vodafone, Jet Airways).
- Weekly log returns, their mean (return) and standard deviation (volatility), and a return vs volatility plot to see which stocks are worth holding.

## Workflow

```mermaid
flowchart TB
    D["Company_Data2015-1.xlsx<br/>3,478 × 67"] --> T["Target: default<br/>(next-year net worth ≤ 0)"] --> CL["Outliers · missing values"] --> EDA --> SEL["VIF + p-value<br/>feature selection"]
    SEL --> LR["Logistic Regression<br/>cut-off 0.17"] & RF[Random Forest] & LDA
    LR & RF & LDA --> EV["Accuracy · recall · AUC"]
    MR["Market+Risk+Dataset.csv"] --> RET["Weekly log returns<br/>return vs volatility"]
```

## Prerequisites

- Python 3.9+ and Jupyter
- `pandas`, `numpy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`, `openpyxl`

## Setup and run

```bash
git clone https://github.com/deept-agl/Financial_Risk_Analytics_Project.git
cd Financial_Risk_Analytics_Project
pip install pandas numpy statsmodels scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook
```

Open `FRA_Mil_1 and 2_Deepti.ipynb` (full Part 1) and `FRA Mil-2 part 2_Deepti.ipynb` (market risk). All data files are in the repo. The reports are the two `.docx` files.

## Results

| Model | Accuracy | Notes |
|---|---|---|
| **Logistic Regression** | ~83% (cut-off 0.17) | Best balance of accuracy and explainability |
| Random Forest | ~98% | Overfits; doesn't generalise as well |
| LDA | ~91% | Consistent and cheap to run |

**Default signals:** high total debt, weak net working capital, low market cap, falling gross block growth (ROG) and low cash earnings per share.

**Use it for:** screening borrowers early, and watching companies whose leverage rises while liquidity falls.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ImportError: openpyxl` | `pip install openpyxl` (needed to read `.xlsx`). |
| Logistic regression doesn't converge | Scale the features or drop highly collinear variables (check VIF). |

## What you'll learn

- Building a default flag and handling an imbalanced target
- Feature selection with VIF and p-values
- Choosing a probability cut-off for a business goal, not just 0.5
- Basic return and volatility analysis for market risk
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
