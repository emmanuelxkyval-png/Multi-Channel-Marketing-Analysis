# Multi-Channel Marketing Analysis - Multiple Linear Regression

This project performs a Multiple Linear Regression analysis to understand the relationships between product sales and advertising budgets allocated to different marketing channels: TV, Radio, and Social Media, along with Influencer categories.

The goal is to analyze the return on investment (ROI) of each channel, check for multicollinearity, fit an Ordinary Least Squares (OLS) regression model, validate statistical assumptions, and synthesize findings into a budget allocation recommendation.

## Dataset Description

The dataset (`c107fa55-45be-4f9c-8f61-088e88d1fb0c.csv`) contains 572 observations with the following variables:
- **TV**: Promotion level (Low, Medium, High)
- **Radio**: Continuous variable representing advertising spend on Radio
- **Social Media** (renamed to **Social_Media** in analysis): Continuous variable representing advertising spend on Social Media
- **Influencer**: Categorical variable representing the size category of the influencer (Micro, Macro, Nano, Mega)
- **Sales**: Continuous target variable representing product sales

## Environment Setup

To set up the local development environment and run the analysis notebook, install the following dependencies:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy jupyter
```

## Running the Analysis

Open the Jupyter Notebook to review the analysis and results:

```bash
jupyter notebook multiple_regression_analysis.ipynb
```

## Key Findings

1. **Multicollinearity Diagnostic**: The correlation between Radio and Social Media advertising budgets is approximately 0.63. Their Variance Inflation Factor (VIF) is 5.17, which indicates moderate to high multicollinearity.
2. **Model Simplification**: In the full OLS model containing all predictors:
   - TV levels (Low and Medium relative to High baseline) are highly significant (p = 0.000).
   - Radio is highly significant (p = 0.000).
   - Social Media (p = 0.837) and Influencer size categories (p-values > 0.3) are not statistically significant.
   - Dropping Social Media and Influencer leads to a simplified model (`Sales ~ C(TV) + Radio`) with an Adjusted R-squared of 0.904 (slightly higher than the full model's 0.903) and a much higher F-statistic (1783 vs 760.4).
3. **Model Coefficient Interpretation**:
   - **Intercept (218.5261)**: Average Sales when TV promotion is High and Radio spend is $0.
   - **Low TV promotion (-154.2971)**: Holding Radio spend constant, switching from High to Low TV promotion is associated with a decrease of 154.2971 sales units.
   - **Medium TV promotion (-75.3120)**: Holding Radio spend constant, switching from High to Medium TV promotion is associated with a decrease of 75.3120 sales units.
   - **Radio (2.9669)**: Holding TV promotion level constant, each additional $1K spent on Radio is associated with an average increase of 2.9669 sales units.

## Business Recommendations

- **Maintain High TV Promotion**: TV promotion is the strongest driver of Sales. High TV promotion outperforms Medium TV by 75.3120 units and Low TV by 154.2971 units.
- **Invest in Radio**: Radio spend has a strong, significant positive impact on Sales, returning an estimated $2.97 in sales increase for every additional $1.00 spent.
- **Reallocate Social Media and Influencer Budgets**: Since Social Media and Influencer channels showed no statistically significant direct impact on Sales, consider shifting budget from these channels to TV and Radio to optimize overall marketing ROI.
