# Dairy Milk Yield Prediction & Classification (R)

A statistical modeling and machine learning project in **R Markdown** analyzing dairy farm production records (`reco14010405.csv`) to predict milk yield (`record`) and classify high-producing cows based on housing lot (`baharband`), lactation/parities (`shirwary`), and days open (`opendays`).

## Overview & Modeling Approaches

1. **Exploratory Data Analysis & Preprocessing:**
   - Cleaned missing observations and visualized the distribution of daily/lactation milk yield records (`record`).
   - Engineered a binary target variable (`Highrecord`) split at the median yield to distinguish high-producing vs. standard-producing cattle.

2. **Regression Modeling (Continuous Yield Prediction):**
   - **Multiple Linear Regression (`lm`):** Modeled milk yield as a linear function of `baharband`, `shirwary`, and `opendays`, accompanied by 4-panel residual diagnostic plots.
   - **Polynomial Regression (`poly`, degree 2):** Captured non-linear relationships across predictors and evaluated fit via actual-vs-predicted parity plots.

3. **Classification Modeling (High-Yield Identification):**
   - **Logistic Regression (`glm`):** Estimated log-odds and feature significance for predicting high milk production (`Highrecord`).
   - **K-Nearest Neighbors (`KNN`, $k = 5$):** Standardized predictors (`scale()`) on a 70/30 train-test split, achieving baseline classification accuracy and evaluating subgroup accuracy across individual housing lots (`baharband` 1–10) using `ggplot2`.

## Tech Stack
- **Language:** R (R Markdown)
- **Libraries:** `class`, `ggplot2`, `knitr`

## Files
- `dairy_milk_yield_modeling.Rmd`: Complete R Markdown analysis containing data cleaning, regression models, KNN classification, and diagnostic visualizations.
