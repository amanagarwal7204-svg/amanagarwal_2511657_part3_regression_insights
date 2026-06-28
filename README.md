# Store Performance Regression Analysis
**Business problem summary:**
This project focuses on building a multiple linear regression model to predict and analyze the drivers of store performance using retail data.Retail management requires an understanding of which operational and locational factors drive monthly sales performance. 

*This analysis addresses the core business question:* which variables most reliably predict monthly sales across retail stores, and how much of the variation in sales can be explained by measurable store characteristics? The findings are intended to support data-driven decisions around marketing investment, inventory management, customer experience, and store location strategy.


## Dataset Description

The dataset contains 320 observations representing monthly performance records across multiple retail store locations. Each record captures one store in one month across a four-month period from January 2025 to April 2025.

### 1. Dependent Variable (Target)
* `monthly_sales`: The primary continuous numerical metric we aim to predict and explain using the regression model.
    * Note: `monthly_profit` is provided as an optional secondary business metric but will be excluded from the main sales regression to avoid target leakage/confounders.

### 2. Potential Independent Variables (Predictors)
* Numerical Predictors:
    * `marketing_spend`: Continuous (₹) — expected positive impact on sales.
    * `footfall`: Discrete Count — expected strong positive driver of sales.
    * `avg_discount_pct`: Continuous (%) — affects transaction volume and average ticket size.
    * `staff_count`: Discrete Count — proxy for store capacity/service level.
    * `inventory_availability_pct`: Continuous (%) — ensures demand is met.
    * `competitor_distance_km`: Continuous (km) — proxy for market competition.
    * `customer_rating`: Continuous (1-5 scale) — proxy for customer satisfaction.
* Categorical Predictors:
    * `region`: Nominal (East, West, North, South).
    * `store_type`: Nominal (Mall, High Street, Residential, Airport).
* Binary Indicator:
    * `holiday_flag`: Binary (0 or 1) — accounts for seasonal/holiday spikes.

### 3. Variables Needing Cleaning or Transformation
* `avg_discount_pct` & `inventory_availability_pct`: Ensure these are uniformly represented as decimals (e.g., `0.15` and `0.85`) rather than a mix of percentages and decimals before running regressions.

* `month`: Dates cannot be fed directly into standard linear regression. This should be used to extract seasonal features (e.g., Quarter) if needed, or treated as a categorical block if tracking month-over-month shifts.
* Missing Data Imputation: Identified missing entries within the `customer_rating` and `competitor_distance_km` columns. To maintain dataset size and prevent row-deletion bias during calculation, all blank areas were filled using their respective column averages—imputing a mean rating of 3.92 and a mean competitor distance of 8.67 km.
### 4. Regression Approach
Three regression models were built and compared :

**SR1 — Simple Regression 1:** monthly_sales regressed on marketing_spend alone. Used to establish the baseline explanatory power of marketing investment as a single predictor.

**SR2 — Simple Regression 2:** monthly_sales regressed on footfall alone. Used to test whether customer traffic volume is a stronger standalone predictor than marketing spend.

**MR — Multiple Regression:** monthly_sales regressed on all 11 independent variables simultaneously, including numerical predictors and dummy variables for region and store type. This is the final and preferred model.

*All models were run using the Excel Data Analysis ToolPak Regression function on cleaned and prepared data. Residuals and fitted values were output automatically and stored in the respective regression sheets for further analysis.* 


### 5. Variables Not Useful for Regression
* **`store_id`**: High-cardinality unique identifier. It acts as a primary key and offers no predictive or generalizable value to a regression model.
* **`monthly_profit`**: Since profit is directly derived from sales and costs, including it as a predictor for sales would create severe logical/endogeneity issues.

### 6. Dummy Variable approach: 
Categorical variables were converted into binary dummy variables to allow inclusion in the regression model.

**Region:** Four categories — East, North, South, West. East was selected as the baseline and excluded. Three dummies were created: reg_North, reg_South, reg_West. Coefficients for these variables represent performance relative to East region stores.

**Store Type:** Four categories — Mall, Airport, High Street, Residential. Mall was selected as the baseline and excluded. Three dummies were created: type_Airport, type_HighStreet, type_Residential. Coefficients represent performance relative to Mall stores.

This approach avoids the dummy variable trap whereby including all categories would create perfect multicollinearity and prevent the model from running.
## 7. Model Comparison Summary

| Metric               | SR1 (marketing_spend) | SR2 (footfall) | MR (all variables) |
|----------------------|-----------------------|----------------|--------------------|
| R-squared            | 0.1672                | 0.7363         | 0.8320             |
| Adjusted R-squared   | 0.1646                | 0.7355         | 0.8260             |
| F-statistic          | 63.8649               | 887.8488       | 138.6813           |
| Significance F       | 2.48006E-14           | 4.75036E-94    | 3.1219E-112        |
| SSE                  | 2.86065E+12           | 9.05904E+11    | 5.77058E+11        |
| Standard Error       | ₹94,846               | ₹53,374        | ₹43,285            |
| Overall Significant? | Yes                   | Yes            | Yes                |
| Preferred Model?     | No                    | No             | Yes                |

## 8. Final Model Selected

The Multiple Regression model (MR) was selected as the final model based on the following criteria:

- Highest R-squared at 0.8320, explaining 83.2% of the variation in monthly sales
- Lowest SSE at 5.77 × 10¹¹, confirming the smallest overall prediction error
- Lowest standard error of ₹43,285, meaning predictions are on average closest to actual sales
- Satisfies all assignment requirements including at least 3 numerical predictors and at least 1 dummy variable
- Seven of eleven predictors are statistically significant at p < 0.05, confirming the model is not overfitted with irrelevant noise

The four non-significant variables (avg_discount_pct, reg_North, type_Airport, type_HighStreet) were retained in the model to document their lack of significance and satisfy the requirement to identify statistically weak variables.

## 9. Business Recommendation

Based on the final model, the following actions are recommended for retail management:

**Prioritise footfall growth:** Footfall is the single strongest predictor of monthly sales with a coefficient of ₹34.00 per additional visitor. Initiatives such as promotional events, loyalty programmes, and improved store visibility should be treated as primary revenue levers.

**Maintain marketing investment:** Every ₹1 of marketing spend returns ₹1.20 in sales after controlling for all other factors. Marketing budgets should be maintained and evaluated against this benchmark.

**Improve inventory availability:** A 10 percentage point improvement in stock availability is associated with approximately ₹30,018 more in monthly sales. Supply chain reliability and stock replenishment processes should be prioritised, particularly during peak trading months.

**Invest in customer experience:** Each one-point improvement in customer rating adds ₹13,548 to monthly sales. Staff training, store environment, and after-sales service are financially measurable priorities, not discretionary ones.

**Account for structural store differences:** Residential stores underperform Mall stores by ₹29,092 per month on average. Sales targets, staffing levels, and resource allocation should reflect this structural disadvantage rather than applying uniform benchmarks across all store types.

**Investigate regional performance gaps:** South and West stores outperform East stores by approximately ₹18,000 per month. Regional management should investigate whether operational best practices from South and West stores can be replicated elsewhere.



## 10. Assumptions and Limitations

**Assumptions:**
- A linear relationship exists between each independent variable and monthly sales
- Residuals are normally distributed with a mean of approximately zero, which is confirmed by the sanity check in the 6_Predictions_Residuals sheet
- Independent variables are not perfectly correlated with one another
- Observations are independent across stores and months

**Limitations:**
- The dataset covers only four months from January to April 2025, which is insufficient to capture seasonal trends or annual sales cycles

- Causality cannot be established from regression alone. A significant coefficient confirms association, not that changing the variable will directly cause a change in sales

- Four variables were not statistically significant in the MR model, suggesting the model could be refined with a larger dataset or additional variables

- The model does not account for competitor activity, macroeconomic conditions, or store-level factors such as management quality and local demographics, all of which likely explain part of the remaining 16.8% of unexplained variance

- Residual analysis identified High Street and West region stores as having the widest prediction errors, suggesting the model is less reliable for these segments than for others

---

## 11. Screenshots Included

The following screenshots are included as supporting evidence of the regression analysis conducted in Excel:

1. simple_regression_output.png
2. multiple_regression_output.png
3. residuals_preview.png
4. model_comparison_preview.png
