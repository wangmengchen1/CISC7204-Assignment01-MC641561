# CISC7204 Assignment 01 — WANG MENGCHEN (MC641561)

**Course:** CISC7204 Data Science and Data Visualization, University of Macau
**Student:** WANG MENGCHEN, MC641561

This repository showcases the two final/practice analysis projects completed for
Assignment 01, covering data importing, wrangling, exploratory data analysis,
model development, and model evaluation.

## Projects

### 1. House Sale Price Prediction — King County, USA (Final Project)

- **Notebook:** `house_sales_final_project.ipynb`
- **Research question:** How do house attributes relate to sale price, and how
  well can regression predict it?
- **Dataset:** King County home sales, May 2014 – May 2015 (Kaggle / IBM
  SkillsNetwork course copy; educational use only). The notebook downloads the
  CSV from the course-provided URL.
- **Methods:** pandas cleaning and imputation; Seaborn boxplot and regression
  plots; single-feature and multi-feature linear regression; scaled polynomial
  pipeline; Ridge regression with a held-out split; R² evaluation.
- **Key findings:** `sqft_living` and `grade` correlate most positively with
  price; the polynomial pipeline reaches R² 0.751 on training data, and the
  Ridge polynomial model reaches R² about 0.70 on the held-out test split.
- **Limitation:** Sample covers one county and one two-year period; mean
  imputation was used for missing bedrooms/bathrooms; spatial effects are only
  partially modeled.

### 2. Medical Insurance Cost Prediction (Practice Project)

- **Notebook:** `medical_insurance_practice_project.ipynb`
- **Research question:** Which factors drive medical insurance charges, and how
  well can regression predict them?
- **Dataset:** `medical_insurance_dataset.csv` — age, gender, BMI, number
  of children, smoker status, region, and insurance charges.
- **Methods:** exploratory analysis and boxplots; smoker-only and all-feature
  linear regression; polynomial pipeline; Ridge and Ridge-polynomial models;
  R² evaluation on train and test splits.
- **Key findings:** Smoker status alone gives R² 0.62; all-feature linear
  regression 0.75; the polynomial pipeline 0.85; Ridge polynomial on test
  data about 0.78. Smokers show a clearly higher charge distribution.
- **Limitation:** Conclusions apply to this sample only; categorical encoding
  is basic; results may not generalize to other insurance populations.

## Supporting data

The remaining CSV files are the course datasets used in the earlier
Module 01–05 labs (used cars, laptops, automobile/auto insurance subsets).

## Reproduction

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Open the notebooks in Jupyter Notebook / JupyterLab and run the cells in
   order. The house-sales notebook fetches its dataset from the course URL;
   the insurance notebook reads `medical_insurance_dataset.csv`.

## Responsible sharing

Course datasets are used for educational purposes only. No passwords, API
keys, or personal data are included in this repository.
