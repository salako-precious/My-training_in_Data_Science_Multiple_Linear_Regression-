# My-training_in_Data_Science_Multiple_Linear_Regression-
Documenting my data science journey made me realize how essential package collaboration is. Moving from scikit-learn to statsmodels showed me that no single tool holds all the answers—and that’s what makes statistical modeling so much fun.
[Uploading Environmental_indicator.ipynb…]()


# Environmental Indicators Analysis: Multiple Linear Regression & Model Diagnostics

This repository explores socio-economic and environmental factors influencing land degradation across various countries using the `enviro_indicators` dataset. Beyond model building, this project focuses on **statistical rigor**, diagnostic checks, and validating Ordinary Least Squares (OLS) assumptions to ensure accurate inference.

---

## 📋 Dataset Description

The dataset consists of 32 country-level observations measuring key ecological and demographic variables:

| Column | Description |
| :--- | :--- |
| `country` | Name of the country |
| `forest_coverage` | Percentage of land covered by forests (%) |
| `biodiversity_index` | Index measuring organism variability within the ecosystem |
| `protected_areas` | Percentage of land legally designated as protected (%) |
| `deforestation_rate` | Annual rate of deforestation (%) |
| `carbon_sequestration` | Carbon absorbed by forests (metric tons per hectare) |
| `soil_erosion` | Annual rate of soil loss (tons per hectare per year) |
| `land_degradation` | **(Target)** Percentage of land classified as degraded (%) |
| `rural_population` | Percentage of population living in rural areas (%) |
| `population_density` | Average population density (people per sq. km) |

---

## 🛠️ Key Concepts & Statistical Diagnostics Covered

Rather than fitting a regression model blindly, this project inspects and addresses classical OLS linear regression assumptions step-by-step:

- **Data Exploration & Descriptive Statistics**: Evaluated metric distributions, zero duplicate records, and variable missingness using `pandas` and `statsmodels`.
- **Multicollinearity Analysis**: Computed correlation matrices to identify highly correlated predictors (e.g., strong correlation between `deforestation_rate` and `biodiversity_index` at ~$0.92$).
- **Linearity & Residual Analysis**: Checked for linear relationships between features and the target variable.
- **Normality of Residuals**: Validated error term distributions using Quantile-Quantile (Q-Q) plots and statistical tests via `statsmodels.graphics.gofplots.qqplot`.
- **Homoscedasticity**: Verified constant variance of residual terms.
- **Outlier & Influence Detection (Cook's Distance)**: Applied `OLSInfluence` to calculate Cook's Distance and leverage values, identifying influential data points impacting regression coefficients.

---

## 🛠️ Libraries

- **Python 3.x**
- **Data Manipulation**: `pandas`, `numpy`
- **Statistical Modeling**: `statsmodels.formula.api` (`smf`), `statsmodels.stats.api`
- **Model Diagnostics**: `statsmodels.stats.outliers_influence.OLSInfluence`
- **Data Visualization**: `matplotlib`

---

## 🚀 Key Takeaways

1. **Correlation ≠ Causation**: High collinearity between environmental factors (such as deforestation and biodiversity indices) must be addressed to prevent inflated standard errors in coefficient estimates.
2. **Beyond Code Execution**: Fitting $Y = X\beta + \epsilon$ is only the first step. Diagnostic steps—like evaluating leverage points using Cook's Distance and verifying residual distributions—are vital to creating reliable predictive models.
