# Multiple-Linear-Regression-for-Life-Expectancy-prediction-WHO-data-college-

This repository contains the study and implementation of a robust predictive model for Life Expectancy. The project emphasizes advanced statistical diagnostics and variable selection to create an accurate and interpretable model from public health data.

**Keywords:** Multiple Linear Regression (MLR), Statistical Modeling, Model Diagnostics, Multicollinearity, VIF, AIC, Health Analytics, R.

##  Project Goal

The primary goal was to **build a predictive Multiple Linear Regression (MLR) model** to analyze and quantify the individual effect of 21 factors on Life Expectancy.

##  Dataset and Preprocessing

* **Source:** Comprehensive dataset compiled by the **World Health Organization (WHO)**.
* **Target Variable ($Y$):** Life Expectancy.
* **Predictors ($X$):** 21 independent variables, including Adult Mortality, GDP, Schooling, and various immunization rates.
* **Missing Data:** All missing values were handled using the **Mean Imputation method**.

##  Methodology & Model Diagnostics

The project rigorously followed statistical assumptions to ensure the reliability of the final coefficients.

### 1. Multicollinearity Resolution

The initial full model exhibited severe multicollinearity, leading to unstable coefficient estimates.

* **Diagnosis:**
    * **Prima Facie Detection:** Confirmed by high pairwise correlation in the heatmap and a large **Condition Number ($\kappa \approx 39.61$)**.
    * **VIF Analysis:** Calculated **Variance Inflation Factor (VIF)**, identifying critical variables with values up to $112.78$.
* **Solution:** Problematic variables were systematically removed using VIF and **Variance Decomposition Method**, resulting in a final model where **no variable had a VIF greater than 5**.

### 2. Variable Selection

The final subset of regressors was determined to achieve the most parsimonious (simplest yet effective) model.

* **Criterion:** The **Akaike Information Criterion (AIC)** was used. The model with the lowest AIC score was selected.
* **Final Model:** The reduced model consists of **14 variables**.

### 3. Model Assumption Checks

* **Normality of Errors:** The **Normal Q-Q Plot** indicated that the errors were **not normally distributed**, suggesting the need for potential transformations.
* **Homoscedasticity:** The **Residual Plot** (residuals vs. fitted values) showed a non-random pattern, indicating the presence of **Heteroscedasticity** (non-constant error variance).
* **Outliers:** Outliers were detected using **Standardized Residuals** ($|d_i| > 3$) to assess influential data points.

## Key Results and Adequacy

| Metric | Value | Significance |
| :--- | :--- | :--- |
| **Adjusted $R^2$** | **$0.8429$** | The model explains $84.29\%$ of the variation in Life Expectancy.|
| **$R^2_{PRESS}$** | **$0.8445$** | The model is $84.44\%$ efficient in predicting **new, unobserved observations**, confirming its robust generalization capability. |

**Interpretable Insights:**
The calculated coefficients provide actionable insights, such as the significant positive influence of **Schooling** (years of education) and the expected negative correlation with **Adult Mortality**.

---

**Note:** **This project was completed as a team submission for the requirements of a Master of Science in Statistics.**

##  Technology Stack

* **Language:** **Python** , **R**
